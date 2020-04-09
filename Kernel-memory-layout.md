This page describes the way different kernel components are arranged in memory.

So far, we only support the qemu arm32 board and thus we will only provide info about that platform.

## Kernel memory layout on qemu-arm

The details on how we organize some of the kernel components in memory can be found in the [linker script](https://github.com/lzungri/laritos/blob/master/board/qemu-arm-virt/os_memmap.lds.S) for `qemu-arm-virt`.

For more info regarding linker scripts, please refer to https://sourceware.org/binutils/docs/ld/Scripts.html

### Physical memory layout

The full memory layout and other hardware details for the qemu arm virtual machine can be found in [qemu/hw/arm/virt.c](https://github.com/lzungri/qemu/blob/d152be41e3ee65d9e0ec21a624f26d53420cd136/hw/arm/virt.c#L124). Here is an extract of the relevant components:
```c
static const MemMapEntry base_memmap[] = {
    /* Space up to 0x8000000 is reserved for a boot ROM */
    [VIRT_FLASH] =              {          0, 0x08000000 },
    ...
    [VIRT_PCIE_ECAM] =          { 0x3f000000, 0x01000000 },
    /* Actual RAM size depends on initial RAM and device memory settings */
    [VIRT_MEM] =                { GiB, LEGACY_RAMLIMIT_BYTES },
};
```

The previous memory map snippet shows a single flash memory, but in reality, qemu maps two virtual flash memories in that region, each of 64MB (0x04000000 bytes) of size.

Start|Size| Memory
-|-|-
0x00000000|0x04000000 | Flash0
0x04000000|0x08000000 | Flash1
0x40000000|0x40000000 | RAM

### Kernel memory layout
Type|Start|Size| Section| Description
-|-|-|-|-
Flash0|0x00000000|?| Vector table| This table contains the handlers for the reset, undefined instruction, supervisor call (`svc`), illegal prefetch, illegal data address, reserved, irq and fiq exceptions (in that order). It must be located at address 0. Note: The table doesn't contain just the handler address but a branch or load PC instruction to the relevant handler (e.g. `b addr`, `ldr pc, addr`). The assembly code for the vector table is [here](https://github.com/lzungri/laritos/blob/master/arch/arm/armv7-a/vectors.S)
Flash0|?|?|`.text`|Kernel code
Flash0|?|?|`.rodata`| Readonly data (constants)
Flash0|?|?|Module descriptors|Null-terminated array of module descriptors pointers. See [[Kernel glossary]] for info about modules
Flash0|?|?|Test descriptors|Null-terminated array of test descriptors pointers, i.e. test cases. Only available if `CONFIG_TEST_ENABLED=y`
Flash0|?|?|Board information|Board specification (similar to the Linux device tree)
Flash0|0x00100000|0x00400000|`kinfo.img`| 4MB ext2 filesystem containing kernel info such as symbols, version, etc
RAM|0x40000000|?|`.data`|  Global variables with a pre-defined value that can be changed in runtime. This section will be copied from flash memory into ram (code [here](https://github.com/lzungri/laritos/blob/6d502b5046dbebd15abc456c6ff3db708b5978c0/arch/arm/armv7-a/start.S#L67))
RAM|?|?|`.bss`|Global variables that are initialized to zero or do not have explicit initialization in source code. This section will be manually allocated (and zeroed) in ram (code [here](https://github.com/lzungri/laritos/blob/6d502b5046dbebd15abc456c6ff3db708b5978c0/arch/arm/armv7-a/start.S#L83))
RAM|?|CONFIG MEM HEAP SIZE|Kernel heap (including process images)| Area allocated for kernel dynamic memory, e.g. `malloc()`, `calloc()` and friends. IMPORTANT: This area is also used for allocating process images, each process has a `.text`, `.data`, `.got`, `.bss`, heap, and stack sections
RAM|?|6 * CONFIG MEM STACK SIZE PER MODE|Kernel stack| laritOS allocates stacks for the fiq, irq, undef, abort, svc processor modes and a temporal stack for exception handlers. NOTE: User mode stack will be allocated in the address space of each process (i.e. in the process image allocated in the kernel heap)


***


<p align="center">
<img src="https://media.giphy.com/media/29psbxDByiFlm/giphy.gif" width="200">
</p>