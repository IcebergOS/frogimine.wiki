# THIS DOCUMENT : UPDATE NEEDED
---
# Source Tree Design
* **Itself**, kernel.cpp, Makefile and the main and essential part
* **Drivers/** Put all the modules and drivers here
* **Drivers/${ARCH}/** Multiarch folder
* **Drivers/${ARCH}/Boot/** Files about booting, e.g. bootstrap
* **Drivers/${ARCH}/Basic/** Basic module of the arch, e.g. memory, debug, multi thread ...
* **Drivers/${ARCH}/.../** Other in kernel modules served as a driver
* **Drivers/${ARCH}/IOMod/** The driver server which connect the _kernel_ with _userspace driver_

# Kernel Design

![Iceberg OS](http://icebergos.github.io/Cryst/images/iceberg-os-design.svg)

Cryst is a **hybird kernel**. It has few in-kernel modules served as drivers, and it also has _driver server_, enables the _userspace driver_

### Things should be in kernel and kernel space:
1. Memory management
1. Process and thread management
1. Driver server
1. Partial Posix support (e.g. IPC, fork, ...)
1. Kernel IDLE
1. IDT & GDT Management

### Things should be in kernel but userspace (or in process)
1. File system
1. Binary Loader (e.g. ELF Loader)

### Things should not be in kernel but in userspace process:
1. Graphical drivers
1. Display servers
1. Block devices support
1. ...
