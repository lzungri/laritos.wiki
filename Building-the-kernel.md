# Building the kernel

This section describes the steps and tools required for configuring and building the operating system.


## Kernel build system (kbuild)

As some of you may know, Linux has a very powerful build system called `kbuild` capable of handling hundreds of source files and other resources in a relatively elegant way (unfortunately, it still uses the ugly and messy `make` tool). Two other great features are that it allows you to easily select which pieces of software you want to include in your build and also to define a set of default configuration values for your kernel, which can be easily changed through "user-friendly" interfaces.

For all these reasons, I've decided to use this builder in laritOS as well. Unfortunately, the `kbuild` system is quite hardcoded and tied to the Linux kernel so I had to spend some time customizing its makefiles to port it to laritOS, but the work was worth it.

From a `kbuild` user point of view, there are two mandatory and one optional step you need to follow in order to build a project:
1. Select a default configuration for you build, for example select the config for compiling a kernel for a Pixel 3 arm64 Android device. The possible configurations are represented as different `defconfig` files.

   Once you choose the `defconfig`, a new file named `.config` will be created under your output folder containing all the configuration values taken from the given `defconfig` or a default value if not present in your file. This `.config` file is the ultimate configuration to be used by the build

1. **[optional]**: If you want to choose a value different than the one assigned by the `defconfig`, you can run a tool such as `make menuconfig` to open a text-based interface for browsing and setting values. Once you save your changes, the `.config` will be updated accordingly

1. Run `make` to build your kernel

For more information about `kbuild`, please read:
* https://www.kernel.org/doc/Documentation/kbuild/makefiles.txt
* https://www.linuxjournal.com/content/kbuild-linux-kernel-build-system

## Building the kernel

So far, laritOS only supports the arm32 qemu vm target board, thus we will only describe the build steps for that platform.

### Building the kernel for `qemu-arm-virt`

1. As previously mentioned, the first step is to select a configuration for the kernel. Since we are targeting the qemu arm virtual machine, we will choose the [board/configs/qemu_arm_virt_defconfig](https://github.com/lzungri/laritos/blob/master/board/configs/qemu_arm_virt_defconfig). You can do that with the following command:
   ```
   CROSS_COMPILE=arm-none-eabi- make qemu_arm_virt_defconfig
   ```
   A few comments here:

      1. No need to indicate the full path of the `defconfig` file
      1. `CROSS_COMPILE` environment variable: As mentioned in [[Setting up a build environment]] we are building a kernel for an architecture different than the one used by the host, therefore we need a compiler customized for that platform

1. Set your own configuration values for the build with:
   ```
   CROSS_COMPILE=arm-none-eabi- make menuconfig`
   ```

<p align="center">
    <img src="https://github.com/lzungri/laritos/wiki/resources/menuconfig.gif" width="600">
</p>

1. Build!:
   ```
   CROSS_COMPILE=arm-none-eabi- make   # if you have <n> processors you can speed it up with -j<n>
   ```

<p align="center">
    <img src="https://github.com/lzungri/laritos/wiki/resources/build.gif" width="600">
</p>

If everything went well, you should have the three images required to launch the OS under the `bin` directory:
|Image|Description|
|-----|----|
|`kernel.img`|Contains the kernel, board information, drivers, tests (if test config was enabled), and others|
|`system.img`|Readonly file system containing resources for the OS such as configuration files, pre-installed binaries and their resources, etc|
|`data.img`|Read/write file system for storing user data. Data saved here will be persistent across reboots|
