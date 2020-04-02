## Quick guide to the source code

Here is a non exhaustive list of the remarkable OS components with their links to the source code
 
### armv7a specific code
| Module | Link |
|--|--|
| Bootloader and vector handlers  | [arch/arm/armv7-a/vectors.S](https://github.com/lzungri/laritos/blob/master/arch/arm/armv7-a/vectors.S) and [arch/arm/armv7-a/asm-macros.S](https://github.com/lzungri/laritos/blob/master/arch/arm/armv7-a/asm-macros.S)  |
| Assembly initialization code | [arch/arm/armv7-a/start.S](https://github.com/lzungri/laritos/blob/master/arch/arm/armv7-a/start.S) |
| Context switch implementation | [arch/arm/armv7-a/include/arch/context.h](https://github.com/lzungri/laritos/blob/master/arch/arm/armv7-a/include/arch/context.h) |
| atomic32/64 types implementation | [include/arch/atomic.h](https://github.com/lzungri/laritos/blob/master/arch/arm/armv7-a/include/arch/atomic.h) |

### Board resources for 'Qemu arm virtual machine'
| Module | Link |
|--|--|
| Board information | [board/qemu-arm-virt/default.bi](https://github.com/lzungri/laritos/blob/master/board/qemu-arm-virt/default.bi)| 
| Kernel linker script | [board/qemu-arm-virt/os_memmap.lds.S](https://github.com/lzungri/laritos/blob/master/board/qemu-arm-virt/os_memmap.lds.S) |
| `defconfig` file | [board/configs/qemu_arm_virt_defconfig](https://github.com/lzungri/laritos/blob/master/board/configs/qemu_arm_virt_defconfig) | 

### Misc
| Module | Link |
|--|--|
| Scheduler core source | [core/sched/core.c](https://github.com/lzungri/laritos/blob/master/core/sched/core.c) |
| Process management | [core/process/core.c](https://github.com/lzungri/laritos/blob/master/core/process/core.c)
| `init` process code (first process launched by the OS) | [core/process/init.c](https://github.com/lzungri/laritos/blob/master/core/process/init.c) |
| `ELF32` loader | [core/loader/elf32.c](https://github.com/lzungri/laritos/blob/master/core/loader/elf32.c) |
| Virtual timer code | [core/component/vrtimer.c](https://github.com/lzungri/laritos/blob/master/core/component/vrtimer.c)|
| System call handler | [core/syscall/syscall32.c](https://github.com/lzungri/laritos/blob/master/core/syscall/syscall32.c)

### Drivers
| Module | Link |
|--|--|
| ARM Generic Interrupt Controller v2 (GIC) | [drivers/intc/gicv2.c](https://github.com/lzungri/laritos/blob/master/drivers/intc/gicv2.c) and [include/driver/gicv2.h](https://github.com/lzungri/laritos/blob/master/include/driver/gicv2.h)|
| PL011 UART | [drivers/uart/pl011.c](https://github.com/lzungri/laritos/blob/master/drivers/uart/pl011.c)|
| PL031 RTC | [drivers/rtc/pl031.c](https://github.com/lzungri/laritos/blob/master/drivers/rtc/pl031.c)|

### Test infrastructure
| Module | Link |
|--|--|
| Test case runner code | [test/fwk/core.c](https://github.com/lzungri/laritos/blob/master/test/fwk/core.c)|
| Test cases for process management | [test/tests/core/process/core.c](https://github.com/lzungri/laritos/blob/master/test/tests/core/process/core.c) |
| `ext2` test cases | [tests/core/fs/ext2/core.c](https://github.com/lzungri/laritos/blob/master/test/tests/core/fs/ext2/core.c) |
