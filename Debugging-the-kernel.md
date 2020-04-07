# Debugging the kernel under QEMU

There are two simple steps you need to follow in order to debug your OS:
1. Launch laritOS in debug mode
1. Start the debugger

## Launching OS in debug mode

Run the `launch.py` script with the `-d` option as in:
   ```
   $LARITOS/tools/qemu/launch.py -d
   ```

You should immediately see the following message: 
   ```
   Launching laritOS in debugging mode (listening on :1234)
   ```
Then, the launcher will wait until the debugger is connected.

## Launching the debugger

This tutorial only describes the steps for debugging the OS using the `gdb` command line tool and Eclipse CDT IDE but any other gdb remote client could also be used.

### Debugging with Eclipse

In your Eclipse Navigator window:
1. Expand the `laritos` project then `tools/ide/eclipse`
1. Right click on `laritos-qemu-remote.launch`, then `Debug as -> laritos-qemu-remote`

That's it

### Debugging with `gdb` :muscle: 

laritOS comes with the [tools/gdb/debug.py](https://github.com/lzungri/laritos/blob/master/tools/gdb/debug.py) utility designed to help with the process of debugging an OS running under QEMU.

Open a new terminal and run the following command:
```
$LARITOS/tools/gdb/debug.py
```

The appearance of a beautiful UI will indicate you are all ready for debugging:
<p align="center">
<img src="https://github.com/lzungri/laritos/wiki/resources/debug.gif" width="600">
</p>

## gdb builtin commands for laritOS

I have created a set of gdb commands for helping in the process of debugging the OS:
Command|Description
-|-
los_dump_log_buffer|Print the raw log circular buffer
los_dump_all_regs|Dump all registers
los_sp|Dump stack
los_dump_circbuf_pointers|Dump the pointer of a cirbular buffer
los_dump_circbuf_x|Dump the values (as hex) and pointers (head=green) of a circular buffer
los_dump_circbuf_c|Dump the values (as chars) and pointers (head=green) of a circular buffer
flags|Auxiliary function to print/set ARM cpu flags


You can add more commands in [tools/gdb/gdbinit-common](https://github.com/lzungri/laritos/blob/master/tools/gdb/gdbinit-common)