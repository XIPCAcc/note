# 信号与用户态中断的延迟对比

父进程作为发送方，向子进程发送ctrl-c。内核根据配置决定是给子进程发送SIGINT还是UINTR。

延迟计算从父进程从 write()写入 Ctrl-C 字节开始，到子进程在接收到信号结束，采用Wall Clock Time。

## 串行测试

串行测试是指接收方确认后发送方才发送下一个信号的测试。

[测试程序](https://github.com/XIPCAcc/ctrl-C-uintr/blob/main/tty_isig_latency.c)

[SIGINT数据](https://github.com/XIPCAcc/ctrl-C-uintr/blob/main/latency_mode0_20261106_015842.csv)

[UINTR数据](https://github.com/XIPCAcc/ctrl-C-uintr/blob/main/latency_mode1_20261106_015817.csv)

![累积分布函数](https://github.com/XIPCAcc/ctrl-C-uintr/blob/main/latency_cdf_pair.png)

![延迟分布](https://github.com/XIPCAcc/ctrl-C-uintr/blob/main/latency_hist_pair.png)

两份数据各 10000 轮，对比如下：

| 指标 | SIGINT | UINTR | 备注 |
|---|---:|---:|---|
| min | 4.87us | **2.53us** | 快 1.9 倍 |
| p50 | 8.37us | **4.61us** | 快 1.8 倍 |
| mean | 22.56us | **14.05us** | 低 38% |
| p99 | 106.1us | 96.8us | 接近 |

延迟的基本组成
```
write() 开销 + queue_work 入队 + kworker 唤醒延迟

+ 投递机制开销
         ├─ 信号: IPI + 进内核 + 构信号帧 + IRET (~1-3 µs)
         └─ UINTR: APIC 直接投递 (~几百 ns)
```

在kworker无需唤醒，接收方都在线的情况下，延迟最小，此时UINTR的延迟比SIGINT延迟小2us，主要是UINTR的投递的开销小于SIGINT(SIGINT 需要kill_pgrp 进程组遍历、内核构造信号帧、handler 返回时的sigreturn系统调用；UINTR 硬件直达 handler + uiret 返回)

## 流水测试

流水测试是指发送方固定间隔发送下一个信号的测试。固定间隔从1us到1000us。当间隔小到超过信号处理能力时，后发信号会覆盖前面的信号，导致信号丢失。

[测试程序](https://github.com/XIPCAcc/ctrl-C-uintr/blob/main/tty_isig_freq.c)

时间间隔小于2us时，UINTR会大量丢包，时间间隔小于5us时，SIGINT会大量丢包。

![1us间隔](https://github.com/XIPCAcc/ctrl-C-uintr/blob/main/latency_hist_pair_1us.png)

![5us间隔](https://github.com/XIPCAcc/ctrl-C-uintr/blob/main/latency_hist_pair_5us.png)

![100us间隔](https://github.com/XIPCAcc/ctrl-C-uintr/blob/main/latency_hist_pair_100us.png)


若间隔过小，通知生成之前，Ctrl-C字符会在flip buffer等待，所以排队等待的时间导致延迟逐渐增大。此外，kworker传递信号的速度大于接收方处理的速度，pending信号合并导致丢包。

间隔越大，kworker 在上次处理完后进入空闲态的概率越高，下次处理时需要冷启动唤醒的开销越大。（kworker 唤醒    ~2-3us）

100us间隔时，大部分UINTR延迟都能够落在10us以内。大于100us，kworker则会进入休眠。

200us 和 500us p50 分别达 3.4ms 和 1.5ms。一旦某次调度抖动（kworker被抢占）导致某个 Ctrl-C 没在一个周期内被处理，flip buffer 队列开始累积，下一次冷启动开销可能超过周期，队列再也排不空。

1000us时间隙远大于排空时间，即使偶发抖动也能在下一次发送前彻底清空。
