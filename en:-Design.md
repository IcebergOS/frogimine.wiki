## Source Tree Design
* **/** kernel.cpp, Makefile, etc.: the essential part
* **/arch/** Put all modules and drivers here
* **/arch/${ARCH}/** Folder for multiarch, only i686 at present though
* **/arch/${ARCH}/Boot/** Files for booting, e.g. bootstrap
* **/arch/${ARCH}/Basic/** Basic module for the arch, e.g. basic I/O, memory, debugging, multi threading...
* **/arch/${ARCH}/Device/** Kernel space device drivers that are necessary or can't be abstracted by IOMod, and also some abstraction layers (PCI-E, for example)
* **/arch/${ARCH}/.../** Other in kernel modules served as a driver
* **/arch/${ARCH}/IOMod/** The driver server which connect the _kernel_ with _userspace driver_

## Kernel Design

![Yet another mindmap](http://icebergos.github.io/Cryst/images/iceberg-os-design-en.svg)

Cryst is a **hybird kernel**. It has few in-kernel modules served as drivers, and it also has _driver server_ which enables the _userspace driver_.

### Things should be in kernel and kernel space:
1. Memory management
1. Process and thread management
1. Driver server
1. Partial POSIX support (e.g. IPC and fork)
1. Kernel idle process
1. IDT & GDT Management
1. Hardware abstracted drivers

### Things should be in kernel but userspace (or in process)
1. File system
1. Binary Loader (e.g. ELF Loader)

### Things should not be in kernel but in userspace process:
1. Graphical drivers
1. Display servers
1. Block devices support
1. ...
