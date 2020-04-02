# Running the OS on QEMU

laritOS comes with a python [script](https://github.com/lzungri/laritos/blob/master/tools/qemu/launch.py) for launching the OS under QEMU. Here is some information about its capabilities:
```
$ $LARITOS/tools/qemu/launch.py -h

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

## How to use the launcher

Once your OS is compiled, you can simply run the following command to start the emulation:
   ```
   $LARITOS/tools/qemu/launch.py
   ```

<p align="center">
    <img src="https://github.com/lzungri/laritos/wiki/resources/run.gif" width="600">
</p>

## FAQ

***


### OS is booting OK, but then it fails with "`/sys/bin/shell.elf not found`"

You didn't install the `shell` app into the system image. For instructions on how to build and install apps, please refer to [[Building userspace applications]]

***

### When I run the launcher qemu fails with "`qemu-system-arm: -drive if=sd,cache=writeback,file=/home/lzungri/dev/src/laritos/tools/qemu/../../bin/data.img,format=raw: machine type does not support if=sd,bus=0,unit=0`"

That means your qemu arm version doesn't provide support for SD cards. I suggest using the customized qemu version with SD support, more info [here](https://github.com/lzungri/laritos/wiki/Setting-up-a-build-environment#installing-qemu-customized-version).

If you don't want to use the custom version, then you can remove the sd card device from the qemu command and the board info, here is the patch:
```diff
diff --git a/board/qemu-arm-virt/default.bi b/board/qemu-arm-virt/default.bi
index 8a67a02..ff97feb 100644
--- a/board/qemu-arm-virt/default.bi
+++ b/board/qemu-arm-virt/default.bi
@@ -61,9 +61,6 @@ cfifosched:coop_fifo
 flash0:flash_cfi|baseaddr=0x00000000,sectorsize=262144,nsectors=256,default=y
 flash1:flash_cfi|baseaddr=0x04000000,sectorsize=262144,nsectors=256
 
-# Multimedia card interface (pl181)
-mci0:pl181|baseaddr=0x09090000
-
 # The system image is the first real filesystem mounted by the OS, thus it must be
 # statically mounted during boot. Once it is done, we could dinamically mount other
 # filesystems by reading from /sys/conf/mount.conf
diff --git a/tools/qemu/launch.py b/tools/qemu/launch.py
index 007f44b..aa0dd8b 100755
--- a/tools/qemu/launch.py
+++ b/tools/qemu/launch.py
@@ -61,7 +61,6 @@ def main(args):
 {osdebug} -M {machine} -smp {ncpus} -m {ram}M -cpu {cpu} -nographic \
 -drive if=pflash,file={scriptdir}/../../bin/kernel.img,format=raw,readonly \
 -drive if=pflash,file={scriptdir}/../../bin/system.img,format=raw,readonly \
--drive if=sd,cache=writeback,file={scriptdir}/../../bin/data.img,format=raw \
 {qemulog}".format(
                 arch=args.arch,
                 machine=args.machine,
```

:warning: If you do that, the `/data` partition will not be mounted and thus you will not have any rw storage to save your data

<p align="center">
<img src="https://media.giphy.com/media/vSM0Uu8WrF3fG/giphy.gif" width="150">
</p>


***
