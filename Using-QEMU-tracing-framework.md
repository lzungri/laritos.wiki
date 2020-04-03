# Using QEMU tracing framework

QEMU comes with a very handy infrastructure for tracing its internal flow. The official documentation is here: https://github.com/qemu/qemu/blob/master/docs/devel/tracing.txt

Tracing is enabled by default in laritOS (see [Dissecting the qemu launch command](https://github.com/lzungri/laritos/wiki/Running-the-OS-on-QEMU#dissecting-the-qemu-launch-command)) so the only thing you need to do in order to use it, is to indicate the tracers you want to enable in the [tools/qemu/trace_events](https://github.com/lzungri/laritos/blob/master/tools/qemu/trace_events) file, then relaunch the OS.

Once you quit qemu, the `launcher.py` script will consolidate the trace events and output a report.