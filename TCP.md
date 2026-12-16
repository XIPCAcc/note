# 以Intel IGC网卡为例分析网络协议栈

以太网数据帧到达网卡FIFO后，网卡通过DMA通道将数据写入共享内存，然后发送一个MSI-X中断。
中断触发IGC驱动程序注册的中断处理函数。

![alt text](images\DMA.png)

```
DRAM
┌──────────────────────────────────────────────────────┐
│  RX Ring（描述符数组）                                │
│  ┌─────────┬─────────┬─────────┬─────┬─────────┐     │
│  │ desc[0] │ desc[1] │ desc[2] │ ... │desc[255]│     │
│  │ pkt_addr│ pkt_addr│ pkt_addr│     │ pkt_addr│     │
│  └────┬────┴────┬────┴────┬────┴─────┴─────────┘     │
│       ▼         ▼         ▼                          │
│  ┌─────────┬─────────┬─────────┐                     │
│  │ page A  │ page B  │ page C  │  数据缓冲区          │
│  │[以太网帧]│[以太网帧]│[以太网帧]│                     │
│  └─────────┴─────────┴─────────┘                     │
└──────────────────────────────────────────────────────┘
         ▲                          ▲
         │ DMA 写描述符+帧           │ MMIO 读写寄存器
    ┌────┴──────────────────────────┴────┐
    │              网卡 igc               │
    └─────────────────────────────────────┘
```

## 数据结构

struct igc_ring为保存共享内存元数据的数据结构，记录共享内存的地址、大小、读写位置。

igc_q_vector为传递给中断上下文的数据，里面即保存指向队列的igc_ring 数据，也保用于中断下半部的任务控制块napi_struct结构。

```c
struct igc_ring {
	struct igc_q_vector *q_vector;  /* igc_q_vector 为传递给中断上下文的数据结构 */
	void *desc;                 /* 描述符数组的虚拟地址 */
	dma_addr_t dma;             /* 描述符数组的物理地址 */
	u16 count;                  /* 描述符个数 */
	u16 next_to_clean;          /* 消费者指针 */
	u16 next_to_use;            /* 生产者指针 */
	union {
		struct igc_rx_buffer *rx_buffer_info;  /* buffer 记账数组 */
		struct igc_tx_buffer *tx_buffer_info;
	};
};


struct igc_q_vector {
	struct igc_adapter *adapter;
	void __iomem *itr_register;     /* 中断向量的 MMIO 寄存器地址 */
	struct napi_struct napi;        /* 内嵌的任务控制块 */
	struct igc_ring_container rx, tx;  /* 分别指向接收和发送igc_ring */
	struct igc_ring ring[];         /* igc_ring 的内存本体 */
};
```

每个网卡使用igc_adapter保存整个网卡的私有数据。
```c
struct igc_adapter {
	struct net_device *netdev;        
	struct pci_dev *pdev;
	struct igc_q_vector *q_vector[MAX_Q_VECTORS];   /* 每个网卡可以有多个队列，每个队列一个igc_q_vector */
	struct igc_ring *rx_ring[IGC_MAX_RSS_QUEUES];   /* 每个网卡可以有多个队列，每个队列对应一个MSI-X 中断 */
	struct igc_ring *tx_ring[IGC_MAX_RSS_QUEUES];   /* 每个网卡可以有多个队列 */
	u16 num_q_vectors;
	u16 num_rx_queues;
	...
};
```

中断下半部的任务控制块struct napi_struct。

napi_struct 在网卡中断上下文被挂到 per-CPU 链表 poll_list，并置软中断NET_RX_SOFTIRQ。

```c
/* include/linux/netdevice.h:329 */
struct napi_struct {
	struct list_head	poll_list;      /*  链表挂载点 */
	unsigned long		state;          /*  状态位 */
	int			weight;         /*  预算 = 64 */
	int			(*poll)(struct napi_struct *, int);  /*  回调 */
	struct sk_buff		*skb;           /*  正在合并的 skb */
	int			rx_count;       /*  rx_list 长度 */
	struct hrtimer		timer;          /*  延迟中断定时器 */
	unsigned int		napi_id;        /*  全局唯一 ID */
	struct task_struct	*thread;        /*  threaded 的 kthread */
};
```

## 中断处理函数

igc_msix_ring 是中断处理的入口
```c

static irqreturn_t igc_msix_ring(int irq, void *data)
{
    // 把data 转回igc_q_vector
    struct igc_q_vector *q_vector = data;

    // 把硬件事件转成内核的 NAPI 调度请求
    napi_schedule(&q_vector->napi);

	return IRQ_HANDLED;
}
```

napi_schedule()会关中断，然后发送一个软中断NET_RX_SOFTIRQ，  如果开启 threaded 模式，还会唤醒内核线程napi->thread，这个kthread 专门负责轮询napi_struct（默认情况下它是NULL）。

```c
static inline void ____napi_schedule(struct softnet_data *sd,
				     struct napi_struct *napi)
{

	if (test_bit(NAPI_STATE_THREADED, &napi->state)) {
		thread = READ_ONCE(napi->thread);
		if (thread) {
			if (READ_ONCE(thread->__state) != TASK_INTERRUPTIBLE)
				set_bit(NAPI_STATE_SCHED_THREADED, &napi->state);
			wake_up_process(thread);
			return;
		}
	}

    // 把napi_struct的链表节点 挂到每个 CPU 私有的待轮询 napi 队列softnet_data->poll_list
	list_add_tail(&napi->poll_list, &sd->poll_list);
    // 置起NET_RX_SOFTIRQ 软中断
	__raise_softirq_irqoff(NET_RX_SOFTIRQ);
}
```

net_rx_action() 是NET_RX_SOFTIRQ 软中断的回调函数。

```c

static __latent_entropy void net_rx_action(struct softirq_action *h)
{
    // struct softnet_data *sd = this_cpu_ptr(&softnet_data);          // 读取当前 CPU 的 softnet_data
	for (;;) {
		struct napi_struct *n;

		n = list_first_entry(&list, struct napi_struct, poll_list);

		budget -= napi_poll(n, &repoll);   // 处理数据包
        ....
	}
}

static int __napi_poll(struct napi_struct *n, bool *repoll)
{
    if (test_bit(NAPI_STATE_SCHED, &n->state)) {
        work = n->poll(n, weight);               // 调用 igc_poll(n, 64)，真正从 ring 收包
    }
    ...
    *repoll = true;                              // 标记需要重新轮询
    return work;
}
```

## igc_poll

igc_poll()把网卡 ring 里已经到达的包搬进内核协议栈。

```c
static int igc_poll(struct napi_struct *napi, int budget)
{
	struct igc_q_vector *q_vector = container_of(napi,
						     struct igc_q_vector,
						     napi);
	struct igc_ring *rx_ring = q_vector->rx.ring;

	if (rx_ring) {
		int cleaned = rx_ring->xsk_pool ?
			      igc_clean_rx_irq_zc(q_vector, budget) : // igc_clean_rx_irq_zc() 用户态进程通过 AF_XDP socket 注册的共享内存直接访问数据，实现zero copy
			      igc_clean_rx_irq(q_vector, budget); // 内核 page → skb → 协议栈 → 用户 recv() 再拷贝

		work_done += cleaned;
		if (cleaned >= budget)
			clean_complete = false;
	}
}
```

igc_clean_rx_irq() 读取在DMA共享内存中的数据包，通过build_skb()生成skb
skb是struct sk_buff（socket buffer），是 Linux 内核里"一个网络包"的标准表示 。

驱动从网卡收到的每一个包、协议栈各层之间传递的每一个包、发送队列里排队的每一个包，都是一个 skb。

```
igc_clean_rx_irq
  ├─ igc_build_skb                       // 建 skb
  └─ napi_gro_receive(&q_vector->napi, skb)          // GRO = Generic Receive Offload（通用接收卸载） ，是 Linux 内核在 驱动和协议栈之间 做的一个软件优化：把 同一条流的多个连续小包，在上送协议栈之前合并成一个大包 ，从而减少协议栈需要处理的包数。
       │
       ├─ dev_gro_receive()   GRO：尝试合并同流小包
       └─ napi_skb_finish()    [gro.c L602]
            └─ GRO_NORMAL → gro_normal_one()
                 └─ netif_receive_skb(skb)           [dev.c L5738]   // 进入协议栈
                      └─ netif_receive_skb_internal
                           └─ __netif_receive_skb_core  [dev.c L5273]  // 解析 L2 数据链路层协议,设置 skb->protoco
                                │
                                ├─ eth_type_trans()    [eth.c L155]   // 解析 L3 网络层协议
                                ├─ pt_prev->func() = ip_rcv()   [ip_input.c L555]
                                │    └─ ip_rcv_finish → 路由查找 → ip_local_deliver
                                │         └─ tcp_v4_rcv()   [tcp_ipv4.c L1912]        // 解析 L4 传输层协议
                                │              └─ tcp_data_queue() [tcp_input.c L5007]  挂接收队列
                                │                   └─ skb 挂到 sk->receive_queue
                                │                        └─ sock_def_readable()  ←  UINTR 挂钩点
                                │                             └─ sock_uintr_notify() → 用户态中断
                                │
                                └─ （也可能送 pcap/tap/bridge 等其他接收者）
```


## tcp_v4_rcv

tcp_v4_rcv 是IPv4 TCP包的L4入口函数 ，校验 TCP 包，找到它属于哪个socket，然后交给tcp_v4_do_rcv()进行TCP 状态机处理，最终把数据放进socket的接收队列并通知用户态。

```c
net/ipv4/tcp_ipv4.c

int tcp_v4_rcv(struct sk_buff *skb)
{
    ......
    if (sk->sk_state == TCP_LISTEN) {
		ret = tcp_v4_do_rcv(sk, skb);
		goto put_and_return;
	}
}

int tcp_v4_do_rcv(struct sock *sk, struct sk_buff *skb)
{
    if (sk->sk_state == TCP_ESTABLISHED) {
        ......
        tcp_rcv_established(sk, skb);                           // 进入 established 处理
        return 0;
    }
}

void tcp_rcv_established(struct sock *sk, struct sk_buff *skb)
{
    // 快速路径
    no_ack:
        if (eaten)
            kfree_skb_partial(skb, fragstolen);  // 若数据被合并进上一个 skb，释放空壳
        tcp_data_ready(sk);                      // 通知用户数据可读
        return;
    }

slow_path:

step5:
	reason = tcp_ack(sk, skb, FLAG_SLOWPATH | FLAG_UPDATE_TS_RECENT);
	
	//把 skb 放进接收队列
	tcp_data_queue(sk, skb);

	return;
}

static void tcp_data_queue(struct sock *sk, struct sk_buff *skb)
{
// 顺序到达，则正常处理
queue_and_out:
		eaten = tcp_queue_rcv(sk, skb, &fragstolen);  // 把按序到达的 skb 挂到sk->sk_receive_queue 尾部。sk 是 struct sock，是内核里一个网络连接/套接字的内核态表示，用户态拿到的int fd，在内核里最终对应的就是这个结构体。struct sk_buff_head  sk_receive_queue;
        // struct socket是socket() 系统调用返回的对象，是用户态API 视图，包含file 、ops。
		tcp_fast_path_check(sk);
		if (!sock_flag(sk, SOCK_DEAD))
            // 协议栈向 socket 层报告数据就绪的唯一接口
			tcp_data_ready(sk);
		return;
	}

// 乱序到达，则先存入红黑树，不做处理
out_of_window:
		tcp_enter_quickack_mode(sk, TCP_MAX_QUICKACKS);
		inet_csk_schedule_ack(sk);
}


void tcp_data_ready(struct sock *sk)
{
	if (tcp_epollin_ready(sk, sk->sk_rcvlowat) || sock_flag(sk, SOCK_DONE))
		sk->sk_data_ready(sk); // 通知回调
}
```

sk_data_ready 绑定的回调函数是sock_def_readable()

```c
void sock_def_readable(struct sock *sk)
{
    struct socket_wq *wq;

    rcu_read_lock();
    wq = rcu_dereference(sk->sk_wq);           // 取出等待队列，sk_wq 指向struct socket_wq，里面有一个wait_queue_head_t wait。所有在这个 socket 上阻塞的读者（recv() 阻塞、poll() 、epoll_wait() ）都会把自己挂到这个等待队列上。
    if (skwq_has_sleeper(wq))                  // 有人在等
        wake_up_interruptible_sync_poll(&wq->wait,
                                        EPOLLIN | EPOLLPRI |
                                        EPOLLRDNORM | EPOLLRDBAND);  // 唤醒
    sk_wake_async(sk, SOCK_WAKE_WAITD, POLL_IN);   // 异步通知（SIGIO）
    rcu_read_unlock();

}
```