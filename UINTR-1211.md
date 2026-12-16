
```bash
root@(none):/host/multi-uintr# ./run.sh 257 1
sender: thread 0: register_sender#256 failed: No space left on device (os error 28)
```

sender 进程要给 257 个 receiver 各注册一项 UITT，循环到第 257 个（`#256` ，从 0 计数）时，uintr_register_sender() 系统调用`find_first_zero_bit` 在`uitt_mask` 里找不到空位，返回`entry = 256` ，而`UINTR_MAX_UITT_NR = 256` （ uintr.h:53 ），满足`entry >= UINTR_MAX_UITT_NR` 返回`-ENOSPC`。

```bash
root@(none):/host/multi-uintr# ./run.sh 1 65
receiver: thread 0: arm(0..65) failed: No space left on device (os error 28)
```

receiver线程调用uintr_vector_fd()系统调用，内核里走到`do_uintr_register_vector`当`vector = 64` 时，`uvec >= UINTR_MAX_UVEC_NR` ，而`UINTR_MAX_UVEC_NR = 64` （ uintr.c:186 ） 返回`-ENOSPC`。
