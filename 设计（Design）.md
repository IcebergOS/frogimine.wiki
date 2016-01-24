# Source Tree Design
* **Itself**, kernel.cpp, Makefile and the main and essential part
* **Drivers/** Put all the modules and drivers here
* **Drivers/${ARCH}/** Multiarch folder
* **Drivers/${ARCH}/Boot/** Files about booting, e.g. bootstrap
* **Drivers/${ARCH}/Basic/** Basic module of the arch, e.g. memory, debug, multi thread ...
* **Drivers/${ARCH}/.../** Other in kernel modules served as a driver
* **Drivers/${ARCH}/IOMod/** The driver server which connect the _kernel_ with _userspace driver_

# Kernel Design
Frogimine is a **hybird kernel**. It has few in-kernel modules served as drivers, and it also has _driver server_, enables the _userspace driver_

### Things should be in kernel and kernel space:
1. Memory management
1. Process and thread management
1. Driver server
1. Partial Posix support (e.g. IPC, fork, ...)
1. Kernel IDLE
1. IDT&GDT Management

### Things should be in kernel but userspace (or in process)
1. File system
1. Binary Loader (e.g. ELF Loader)

### Things should not be in kernel but in userspace process:
1. Graphical drivers
1. Display servers
1. Block devices support
1. ...

***

# 源码树设计
* **它自己**, kernel.cpp, Makefile等主要而不可缺少的部分
* **Drivers/** 所有的模块和驱动都放在这里
* **Drivers/${ARCH}/** 为多架构准备的文件夹，目前只有i686
* **Drivers/${ARCH}/Boot/** 启动用的代码，例如启动引导
* **Drivers/${ARCH}/Basic/** 基础模块（适用于当前架构的），比如基础io，内存，多任务
* **Drivers/${ARCH}/.../** 其他的内核内模块或驱动
* **Drivers/${ARCH}/IOMod/** 驱动服务器，用于连接_内核_和_用户空间驱动_

# 内核设计
Frogimine是一个**混合内核**。它有一些处于内核空间的驱动以及_驱动服务器_，使得_用户空间驱动_可以工作

### 这些东西处于内核空间:
1. 内存管理
1. 进程和线程管理
1. 驱动服务器
1. 部分的Posix支持，例如fork和IPC
1. 内核空闲进程
1. IDT与GDT管理

### 这些东西处于内核里但运行在用户空间（或进程）
1. 文件系统
1. 二进制载入器（例如ELF解析器）

### 这些东西不在内核里也不运行在内核空间
1. 图形驱动
1. 显示驱动
1. 块设备驱动
1. 其他等等等等
