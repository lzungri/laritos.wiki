As some of you may know, Linux has a very powerful build system called `kbuild` capable of handling hundreds of source files and other resources in a relatively elegant way (unfortunately, it still uses the ugly and messy `make` tool). Two other great features are that it allows you to easily select which pieces of software you want to include in your build and also to define a set of default configuration values for your kernel, which can be easily changed through "user-friendly" interfaces.

For all these reasons, I've decided to use this builder in laritOS as well. Unfortunately, the `kbuild` system is quite hardcoded and tied to the Linux kernel so I had to spend some time customizing its makefiles to port it to laritOS, but the work was worth it.

## Building a project

From a `kbuild` user point of view, there are two mandatory and one optional step you need to follow in order to build a project:
1. Select a default configuration for your build, for example, select the config for compiling a kernel for a Pixel 3 arm64 Android device. The possible configurations are represented as different `defconfig` files.

   Once you choose the `defconfig`, a new file named `.config` will be created under your output folder containing all the configuration values taken from the given `defconfig` or a default value if not present in your file. This `.config` file is the ultimate configuration to be used by the build

1. **[optional]**: If you want to choose a value different than the one assigned by the `defconfig`, you can run a tool such as `make menuconfig` to open a text-based interface for browsing and setting values. Once you save your changes, the `.config` will be updated accordingly

1. Run `make` to build your OS

## Resources

For more information about `kbuild`, please read:
* https://www.kernel.org/doc/Documentation/kbuild/makefiles.txt
* https://www.linuxjournal.com/content/kbuild-linux-kernel-build-system
