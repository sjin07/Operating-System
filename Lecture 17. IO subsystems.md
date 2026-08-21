# I/O devices

I/O is critical to computer systems, we use buses to send data into other devices

**Buses**: Data paths to transfer information between CPU, RAM, I/O devices
**I/O Buses**: Data path that connects a CPU to an I/O device

**Canonical Device**
- Canonical Device has two components: **interface** and **internals**
- **Interface** has registers: status, command, data
- **Internals** has its CPU, Memory, other chips, ...

**Three Registers**
- **Status** register: show the current status
- **Command** register: tell the device to perform a certain task
- **Data** register: pass the data to the device

**Polling**
- Operating system waits until the device is ready by repeatedly reading the status register
- It wastes CPU time during I/O

**Interrupts**
- Put the I/O request and waits, and context switch to another
- When the device is finished, it raises **interrupt** so the CPU can schedule next process

> [!note] Interrupt is not the best option
> If a device is fast, context switch is more expensive so polling is better than interrupt

**Direct Memory Access (DMA)**
- If CPU copy the data into device, it takes a lot of time
- So, DMA copy the data into device, and it raises an interrupt when it finished -> I/O begins work on disk

**How the OS communicates with the device?**
- I/O instructions: OS send data to specific device registers
- Memory-Mapped I/O
	- Device registers are available in memory locations
	- memory and Device registers shares common memory region

The OS interacts with different specific interfaces with abstraction

**File System Abstraction**
- Application **<- POSIX API ->** File System **<- Generic Block Interface ->** Generic Block Layer **<- Specific Block Interface ->** Device Driver (the part of OS) : translation of commands

OS code contains device drivers, and we can install new device drivers with dynamic linking

