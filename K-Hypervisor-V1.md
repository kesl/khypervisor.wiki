# Hardware Accelerated Hypervisor for ARMv7 Virtualization Extension

## Features
- Hardware Accelerated Hypervisor
    - ARMv7 Virtualization Extensions
    - ‘Hyp’ Mode, 2-Stage Address Translation, and GICv2
- Full Virtualization
    - No Guest Modification Required
- Device Access
    - Device Dedication Model – Each VM Reserves Exclusive Access to Dedicated Hardware Devices
- Supported Guest OS Types: Linux, RTOS and Bare Metal Application
- Tested Target Hardware
    - ARM RTSM VE - FastModels
    - InSignal’s Arndale Board – Exynos 5250

## Limitations
- Single Core Only
- ARM Cortex-A15
- System MMU Not Supported – DMA Operation at Guest Not Supported

## Architecture
The hypervisor consists of a few sub-systems and device drivers. On a target hardware to run a virtualized software system it needs other software components such as boot-loader, software images for guest software such as Linux and RTOS, and the hypervisor image. A boot-loader is responsible for loading the software images of the hypervisor and guest software to designated address in the memory and triggering the very first execution of the hypervisor image in the memory. It is up to the boot-loader use on the target hardware whether to load the software images from the Flash Memory, an SD Card or any storage media it prefers.
Once the whole binary image of the hypervisor and guest OS has been loaded into memory and the hypervisor has begun its execution, the Boot module triggers initialization of other sub-systems such as Memory Management, Virtual Machine Management, Virtual Device Framework and more. Virtual Machine Management sub-system then prepares Virtual Machine environments for each guest OS and launches the first guest OS in the first Virtual Machine. In order to achieve the effect of running multiple Virtual Machines run simultaneously, Scheduler sub-system sets up periodic tick through Timer and Interrupt Controller drivers and repeatedly requests Virtual Machine Management sub-system for switching to a next Virtual Machine to execute until the next tick.

- Boot
- Memory Management
- Virtual Machine, VM, Management
- Virtual Device Framework
- Scheduler
- Virtual Interrupt Management
- Device Drivers
    - Interrupt Controller Driver: ARM GICv2
    - Timer Driver: ARM Generic Timer

### Memory Management Sub-system
Memory Management Sub-system is responsible for initialization of MMU Translation Table, memory allocation. For memory space to be used for Virtual Machines, separate Translation Tables are prepared, intermediate physical address space is allocated and mapped to each Virtual Machine while the hypervisor’s internal memory management is still handled separate. A guest OS software on a Virtual Machine sees the intermediate physical address as physical address. If necessary, the guest OS software can use it’s own MMU to maintain virtual to physical address translation. The hypervisor currently uses 2-Stage Address Translation of ARMv7 Architecture to implement intermediate physical address provided to Virtual Machines.
Since the hypervisor currently uses Dedicated Device Model for device access from Virtual Machines, Memory Management Sub-system assigns physical peripheral base addresses to each Virtual Machines intermediate physical address space. A Virtual Machine can access only those assigned peripheral addresses assigned to it and this avoids accessing hardware resources not allowed to the current Virtual Machine.

### Virtual Machine Management Sub-system
Virtual Machine Management Sub-system creates build time pre-configured number of Virtual Machine environments where each contains context information such as general purpose and system co-processor registers including program counter and stack pointer, Translation Table for intermediate physical address to physical address. At the initialization phase, it initializes launch of the first Virtual Machine to execute the first guest OS software already loaded in memory for immediate execution of the guest OS software at the end of the hypervisor initialization handled in Boot module. For continuous and simultaneous execution of multiple Virtual Machines, Scheduler sub-system periodically requests Virtual Machine Management Sub-system for context switch to a next waiting Virtual Machine to be executed from the point where paused last time. 

### Virtual Device Framework
Virtual Device Framework provides with APIs for defining and registering a new virtual device to be accessed from Virtual Machines is if it were a physical device and the hypervisor take necessary actions every time a Virtual Machine accesses a particular offset of the base register of the virtual device for read or write. 
The attempt to access to an address of a registered virtual device is trapped into hypervisor as a data abort event. The control is then passed to Virtual Device Framework and virtual device registration table is looked up so the address matching virtual device emulates the instruction caused the memory access such as write or read.
Virtual GIC Distributor Device is an example of a virtual device implementation using this framework, currently used in the hypervisor and it provides a Linux guest on a Virtual Machine with view of GIC Distributor so the Linux guest sees this as the real GIC Distributor for interrupt configuration. 
Virtual Interrupt Management Sub-system
To provide guest OS software running on Virtual Machines with impression of interrupt subscription capability’s presence at hardware level, Virtual Interrupt Management Sub-system implements Virtual GIC Distributor using Virtual Device Framework, map of physical IRQs and virtual IRQs for hardware devices dedicated to the current Virtual Machine and delivery of virtual IRQs to the guest OS software. Guest OS software sees virtual IRQs as physical IRQs thanks to ARM GICv2’s Virtualization Support.

### Scheduler Sub-system
Scheduler sub-system makes decision on selecting the next Virtual Machine, time to execute and period of time to kept running. In order to perform this repetitive task periodically, it uses Interrupt Controller driver for reception of interrupt event and uses Timer Driver to setup the interrupt interval and finally asks Virtual Machine Management Sub-system to execute a next selected Virtual Machine until the next time the decision takes place.
For selection a next Virtual Machine, Scheduling Policy module implementation is separate from Scheduler Sub-system so the details of policy implementation can be hidden and independently evolve through development this project. The currently implemented policy is Round Robin that fairly selects the next Virtual Machine form the list managed in Virtual Machine Management Sub-system.

### Device Drivers
While keeping minimal hardware dependency and portability, the hyper manages having minimum number of device drivers: Interrupt Controller Driver for ARM GICv2 and Timer Driver for ARM Generic Timer. These hardware blocks are available on Cortex-A15 based processors.

- Interrupt Controller Driver for ARM GICv2

Implements software interface for accessing Interrupt Controller Hardware from the hypervisor for configuration and reception of IRQ events as well as calling back to registered interrupt handlers per IRQ basis.

- Timer Driver for ARM Generic Timer

Provides the hypervisor with software interface for accessing the Generic Timer Hardware for configuring timer interrupt interval and calling back to registered timer event handlers. The underlying timer handler can be replaced by a new implementation in case ARM Generic Timer is not available and different timer hardware should be used due to the target hardware configuration. 
