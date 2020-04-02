# Directory structure

Here is some information regarding the folder layout of the project.

Folder|Description
------|-----------
arch|Architecture dependent code, there is one subfolder per platform
bin|Build output folder
board|Target dependent resources, there is one subfolder per board
board/configs|All board configuration files. A board can have multiple `defconfig`s, e.g. one configuration with wifi enable, other with wifi+bluetooth enabled
core|Kernel common code, i.e. architecture independent source, here is the good stuff
core/entry|Kernel entry point source folder, `kernel_entry()` is implemented in here, which is called by the bootloader 
core/fs| File system implementations, e.g. Virtual File System (VFS), `ext2`, `pseudofs`
core/libc|Basic libc-like functionality for kernel usage
core/components|Implementation of generic kernel components, such as uart, interrupt controllers, virtual timers, physical timers, etc
core/mm|Memory managers implementation, e.g. slab allocator, freelist heap allocator, etc
core/process|Process-related functionality is implemented here
core/sched|Scheduler-related functionality
core/syscall|Syscall handlers implementation
drivers|Drivers implementation, code that provides an interface between the hardware and the OS
include|Headers
scripts|Linux `kbuild` infrastructure. The builder is so hardcoded I couldn't even rename or move this folder without having to update dozens of files :rage4: 
test|Test-related functionality
test/fwk|Test framework implementation
test/tests|Actual test cases. The structure of this folder mirrors the structure of the `laritos` project, for example, process-related test cases will be located at `test/tests/core/process`, memory manager tests at `test/tests/core/mm/`
tools|Misc utilities for developing, building, debugging the OS


***

<p align="center">
    <img src="https://media.giphy.com/media/XI1FvkWa2oCx8DXAHo/giphy.gif" width="150">
</p>