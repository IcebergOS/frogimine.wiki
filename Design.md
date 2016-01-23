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
