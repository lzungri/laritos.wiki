laritOS comes with a builtin logging framework supporting 7 different types of messages or log levels as they are commonly known.

The log header is located at [include/log.h](https://github.com/lzungri/laritos/blob/master/include/log.h)

# Log levels

. | Level| Description
-|-|-
:boom: | fatal|Any error that causes the OS to terminate
:exclamation: | error|Any non-fatal error
:warning: | warn|Message indicating a potential error
:information_source: | info|Relevant information for the user that is not an error or warning
:beetle: | debug|Information for debugging purposes
:speaking_head: | verbose|Extra information for debugging purposes
:feelsgood: | insane|Extra Extra information for insane developers. Use with caution, it may freeze the system

# How to use the logging system?

Just `#define <log.h>` in your source file and call any logging function, for example:
   ```c
   #include <log.h>

   void func(void) {
      verbose("Entering func()");
   }
   ```

# Enable/disable logging levels

To limit the amount of logging coming out from the kernel, some log levels are disabled by default (i.e. debug, verbose, insane).

There are two ways to (de)increase the log verbosity:
1. On a system basis: Run ` CROSS_COMPILE=<your_ccompiler> make menuconfig`, go to `General -> Logging -> Log level` and (un)check the desired levels
1. On a per-file basis: If you only want to increase the log level to its maximun on a particular file, add the `#define DEBUG` macro at the beginning of your file

Then rebuild the kernel.

# Log circular buffer

The logger saves all the information in a in-memory circular buffer, eventually flushing it to every `logger` component registered in the OS. For example, the qemu arm board creates a logger that flushes the information to the Universal Asynchronous Receiver/Transmitter (UART) serial device. For more info on this logger, refer to [qemu arm board info](https://github.com/lzungri/laritos/blob/6d502b5046dbebd15abc456c6ff3db708b5978c0/board/qemu-arm-virt/default.bi#L31)

NOTE: The logger, by default, doesn't flush its data to any storage device for performance reasons.
