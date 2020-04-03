# Setting up a build environment

This page describes how to setup your environment for working with the OS. So far, it has only been tested under `Ubuntu 18.04.04 LTS`, but you can probably establish the same environment on macOS using `xcode`, `brew`, and other tools.

:information_source: If you don't want to change your host configuration or install any program, I suggest you to work on a virtual machine. I already created one with all the required packages/repos pre-installed, please refer to [[laritOS VM]] page for more info.


## Ubuntu 18.04.04 LTS instructions

<p align="center">
<img src="https://assets.ubuntu.com/v1/048f7fde-ubuntu_black-orange_hex.jpg" width="200">
</p>

### Installing required packages

Install packages with this command:
```bash
sudo apt install git gdb-multiarch pkg-config libglib2.0-dev libfdt-dev libpixman-1-dev flex bison libncurses5-dev
```

### Installing cross compiler

Remember you are going to be building an OS for a target architecture different than your host architecture. For this reason, you cannot use your regular gcc compiler optimized for your host cpu and you must *cross compile* the OS code.

#### ARM 32 bits cross-compiler

So far, we only support `armv7a` which is an ARM 32 bits architecture for `cortex-a` processors with memory management units (MMU). 'a' stands for application (use cases), you can also have `armv7m` for microcontrollers and `armv7r` for realtime use cases, but those two are not supported by the OS yet.

1. Download [gcc-arm-none-eabi-8-2019-q3-update-linux.tar.bz2](https://developer.arm.com/-/media/Files/downloads/gnu-rm/8-2019q3/RC1.1/gcc-arm-none-eabi-8-2019-q3-update-linux.tar.bz2?revision=c34d758a-be0c-476e-a2de-af8c6e16a8a2?product=GNU%20Arm%20Embedded%20Toolchain,64-bit,,Linux,8-2019-q3-update). Other gcc versions may also work, but this particular version is the one I have been using all along and therefore it is more reliable
1. Install it with the following commands:

   ```bash
   mkdir ~/laritos/toolchains
   cp <downloadedfile> ~/laritos/toolchains/
   cd ~/laritos/toolchains
   tar xvfj <downloadedfile>
   ```
1. Add the cross-compiler path to your `PATH` environment variable by adding the following line to your `~/.bashrc`:
   ```bash
   export PATH=~/laritos/toolchains/gcc-arm-none-eabi-8-2019-q3-update/bin:$PATH
   ```

1. Restart your shell or run `source ~/.bashrc` to update your bash session env variables and test the newly installed compiler with `arm-none-eabi-gcc --version`, you should get something like:

   ```
   arm-none-eabi-gcc (GNU Tools for Arm Embedded Processors 8-2019-q3-update) 8.3.1 20190703 (release) [gcc-8- 
   branch revision 273027]
   Copyright (C) 2018 Free Software Foundation, Inc.
   This is free software; see the source for copying conditions.  There is NO
   warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
   ```


### Installing QEMU

<p align="center">
<img src="https://git.qemu.org/?p=qemu.git;a=blob_plain;f=pc-bios/qemu_logo.svg;hb=HEAD" width="200">
</p>

laritOS supports running on a qemu arm virtual machine, if you want to run and test the OS you must install qemu.
There are multiple ways of installing it:
 1. Download the stable version from the official website: [www.qemu.org/download](https://www.qemu.org/download/)
 1. Clone the source code from the official repo: [github.com/qemu/qemu](https://github.com/qemu/qemu)
 1. Clone my customized version of qemu from: [github.com/lzungri/qemu](https://github.com/lzungri/qemu) :point_left: :point_left: :point_left: 

 I recommend the 3rd option for the following reasons:
 1. Since you have the source code, you'll be able to debug not only the OS but also the virtual machine itself. That is a great tool for understanding how particular drivers work (actually, how they are virtualized)
 1. I have added qemu support for the `pl181` Multimedia Card Interface, so that you can mount it on the OS and have a read+write `/data` partition where you can save your data and keep it persistent across OS launches

#### Installing QEMU customized version

1. Clone the repo:
   ```bash
   mkdir -p ~/laritos/src
   cd ~/laritos/src
   git clone https://github.com/lzungri/qemu.git
   cd qemu
   git submodule init
   git submodule update --recursive
   ```
1. Checkout the branch with the `pl181` MCI support:
   ```
   git checkout 4.2.0-rc5/pl181-support-on-arm
   ```
1. Build qemu for arm:
   1. Configure project with tracing enable and debug symbols:
      ```
      ./configure --target-list=arm-softmmu,arm-linux-user --enable-debug  --enable-trace-backends=simple
      ```
   1. Build:
      ```
      make -j4 # Replace 4 with the number of processors you have
      ```
1. Append the following line to your `~/.bashrc` to add the arm binaries folder to your `PATH`:
   ```
   export PATH=~/laritos/src/qemu/arm-softmmu:$PATH
   ```
1. Restart your shell or run `source ~/.bashrc` to update your bash session env variables and test qemu with `qemu-system-arm --version`, you should get something like:

   ```
   QEMU emulator version 4.1.95 (v4.2.0-rc5-1-gd152be41e3-dirty)
   Copyright (c) 2003-2019 Fabrice Bellard and the QEMU Project developers
   ```

***

<p align="center">
  <img width="300" src="https://media.giphy.com/media/Mp4hQy51LjY6A/giphy.gif">
</p>