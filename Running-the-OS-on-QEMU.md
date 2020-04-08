laritOS comes with a python [script](https://github.com/lzungri/laritos/blob/master/tools/qemu/launch.py) for launching the OS under QEMU. 

Once your OS is compiled, you can simply run the following command to start the emulation:
   ```
   $LARITOS/tools/qemu/launch.py
   ```

<p align="center">
    <img src="https://github.com/lzungri/laritos/wiki/resources/run.gif" width="600">
</p>

## Launcher options

To get information regarding the `launcher.py` capabilities, run `$LARITOS/tools/qemu/launch.py -h`:
```
usage: launch.py [-h] [-a ARCH] [-M MACHINE] [-i DATAIMG] [-d] [-D] [-l]

QEMU launcher for laritOS

optional arguments:
  -h, --help            show this help message and exit
  -a ARCH, --arch ARCH  Target architecture (default: arm)
  -M MACHINE, --machine MACHINE
                        Emulated machine type (default: virt)
  -i DATAIMG, --dataimg DATAIMG
                        Filesystem to use as data image. By default, the one
                        under bin/data.img will be used, which is regenerated
                        everytime you build the OS (default: /home/lzungri/dev
                        /src/laritos/tools/qemu/../../bin/data.img)
  -d, --os-debug        Launch laritOS in debugging mode (listening on :1234)
                        (default: False)
  -D, --qemu-debug      Launch qemu in debugging mode (listening on :55555).
                        Useful when you want to debug the emulator itself.
                        Make sure you have the qemu sources and configure the
                        qemu project with: configure --target-list=arm-
                        softmmu,arm-linux-user --enable-debug --enable-trace-
                        backends=simple (default: False)
  -l, --qemu-log        Dump QEMU events such as guest errors, interrupts, cpu
                        resets, etc, in /tmp/qemu.log (default: False)
```


## Dissecting the qemu launch command

<p align="center">
    <img src="https://media.giphy.com/media/CdG1VUd9dXr68/giphy.gif" width="200">
</p>

When you run the `$LARITOS/tools/qemu/launch.py` script, you'll see that one of the first things coming out from the script is the command line used to start the qemu vm. Let's take a closer look at the command and explain a few relavant components:

   ```
   qemu-system-arm
      -no-reboot
      --trace events=/home/lzungri/dev/src/laritos/tools/qemu/trace_events,file=/tmp/laritos_k_zw34t 
      -M virt -smp 4 -m 1024M -cpu cortex-a15 -nographic
      -drive if=pflash,file=/home/lzungri/dev/src/laritos/tools/qemu/../../bin/kernel.img,format=raw,readonly
      -drive if=pflash,file=/home/lzungri/dev/src/laritos/tools/qemu/../../bin/system.img,format=raw,readonly 
      -drive if=sd,cache=writeback,file=/home/lzungri/dev/src/laritos/tools/qemu/../../bin/data.img,format=raw
   ```

* `no-reboot`: Tells qemu to stop virtualization once you reboot the machine (useful to exit from qemu from the guest)
* `--trace`: Enable tracing framework, useful for debugging qemu internal flow. Very useful for debugging drivers
* `-M virt`: Launch the arm generic virtual machine. Other options could be to emulate a real arm board such as `Versatile Express`, `Realview`, and many others
* `-smp 4`: Virtualize 4 CPUs
* ` -m 1024M`: Set guest RAM to 1GB
* ` -cpu cortex-a15`: Virtualize a Cortex-A15 ARM cpu
* `-nographic`: Launch qemu with no graphical support, the emulated serial port output is redirected to the console, and the console input to the serial port
* `-drive if=pflash,file=/home/lzungri/dev/src/laritos/tools/qemu/../../bin/kernel.img,format=raw,readonly`: Mount the kernel onto the first virtual flash as a readonly image. See [Physical memory layout](https://github.com/lzungri/laritos/wiki/Kernel-memory-layout#physical-memory-layout) for more info regarding the qemu arm vm memory layout
* `-drive if=pflash,file=/home/lzungri/dev/src/laritos/tools/qemu/../../bin/system.img,format=raw,readonly`: Mount the system image onto the second virtual flash as a readonly image. See [Physical memory layout](https://github.com/lzungri/laritos/wiki/Kernel-memory-layout#physical-memory-layout) for more info regarding the qemu arm vm memory layout
* `-drive if=sd,cache=writeback,file=/home/lzungri/dev/src/laritos/tools/qemu/../../bin/data.img,format=raw`: Mount the data image onto the sdcard virtual device as a rw image. The sdcard device is part of the customized qemu version I created for laritOS, you can find the details [here](https://github.com/lzungri/qemu/blob/d152be41e3ee65d9e0ec21a624f26d53420cd136/hw/arm/virt.c#L796)

## FAQ

***

### I can't quit QEMU!

Press ctrl-a then x


***


### OS is booting OK, but then it fails with "`/sys/bin/shell.elf not found`"

You didn't install the `shell` app into the system image. For instructions on how to build and install apps, please refer to [[Building userspace applications]]

***

### When I run the launcher, qemu fails with "`qemu-system-arm: -drive if=sd,cache=writeback,file=/home/lzungri/dev/src/laritos/tools/qemu/../../bin/data.img,format=raw: machine type does not support if=sd,bus=0,unit=0`"

That means your qemu arm version doesn't provide support for SD cards. I suggest using the customized qemu version with SD support, more info [here](https://github.com/lzungri/laritos/wiki/Setting-up-a-build-environment#installing-qemu-customized-version).

If you already downloaded the customized qemu and you are still getting this error, then the problem may be that you didn't add the qemu path to your `$PATH` environment variable. Run `which qemu-system-arm`, if the path doesn't match your custom qemu path, then fix it by following the steps [here](https://github.com/lzungri/laritos/wiki/Setting-up-a-build-environment#installing-qemu-customized-version).

If you don't want to use the custom qemu version, you will have to choose a board configuration with no sdcard support. To do that, make sure you configure your OS with `CROSS_COMPILE=arm-none-eabi- make qemu_arm_virt_nosd_defconfig` and then rebuild.

:warning: If you do that, the `/data` partition will not be mounted and thus you will not have any rw storage to save your data

<p align="center">
<img src="https://media.giphy.com/media/vSM0Uu8WrF3fG/giphy.gif" width="150">
</p>


***
