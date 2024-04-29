### Data Representation and Conversion
Binary: A base-2 counting system used in computers that, as the name implies, is binary. This means there are only two digits, 1 or 0.

ASCII: American Standard Code for Information Interchange which is a character encoding standard used in many computer systems.

Hexadecimal: A base-16 counting system used in computing to represent binary in a more readable format.

Floating point variables/values are represented using the 32 bit IEEE floating point standard. It is comprised of a sign, exponent, and mantissa.

### Processors
CPU: Central Processing Unit which processes instructions and data. It sends instructions to store data, move data, compare data, etc.

Computer Clocks: Each pulse of electricity causes the processor to perform an operation. These pulses are measured in Hertz.

Transistor: Made up of an Emitter, the base, and a collector, transistors are turned on and off by the pulses I just discussed in order to act as a “switch” within a computer's hardware.

A multicore CPU is one that contains two or more independent processing units, called cores, on a single chip. Each of these cores can execute instructions independently which allows the CPU to perform at a more efficient speed.

### Processes
Process: A program instance handled by the CPU. It requires time from the processor, memory space, I/O devices, and files.

Process Control Block (PCB): a table to keep track of the state of each of the processes happening on a machine.

Process Scheduling: An operating system’s policies and mechanism that determine the order in which tasks are performed.

A thread is the smallest unit of execution within a process. They share the same memory and resources of the parent process which allows them to execute at the same time. This makes communication and data sharing between threads more efficient.
 
### Secondary Storage
Platter: A single disk in a HDD. Each platter is divided into concentric tracks.

Read/Write: Refers to the ability of a computer to use electrical signals to transfer data and/or in the case of a HDD, use those signals to inscribe 1 or 0 in memory to store data.

SSD: Solid State Drives use DRAM or Flash memory to store/fetch data. They have no moving parts which makes them less prone to failure.

HDD refers to Hard Disk Drives. HDD’s are secondary storage devices that use layers of spinning magnetic platters to store data. A read/write head moves up and down a platter as it spins in order to perform its functions.

### System Integration
Form Factors: In particular, motherboards come in a variety of form factors. These include ATX, ITX,  micro ATX, server types, and proprietary.

GPU: Graphics Processing Unit which is often the physically largest component of a system as well as being the most power hungry. It is important to have good cooling for a GPU as it spits out a bunch of heat.

Power Supply: The PSU must be able to support every part of the PC at its peak power consumption. Different certifications for PSUs determine their efficiency(80+ Bronze, Silver, Gold, Platinum).

Similarly to motherboards, cases also come in a variety of sizes(Mid-tower, full tower, micro atx, etc.). This needs to be taken into account when building a pc as if you don’t have the physical space for your components, you won’t be able to build the pc in the first place.

### System Administration Tools
Task Manager: A built-in tool for Windows that allows the user to observe system tasks and performance from the desktop.

Microsoft Management Console: Used to schedule routine tasks, view system events, monitor shared folders, and manage user accounts, among other functions.

Registry Editor: Allows users to view/edit individual registry values, change settings that have no UI options, and make Reg files that save settings.

Monitoring tools are software applications used by system administrators to monitor the performance and availability of systems, networks, and applications. These tools can collect and analyze information about system resource usage, among other things.

### Input / Output
Parallel Data Transmission: Each byte is sent simultaneously. More bits move at once than in serial transmission but is only effective over short distances.

Serial Data Transmission: Bytes are sent bit-by-bit over a single channel. More effective over longer distances than Parallel.

Polling: The system continuously monitors the I/O device for input. When data arrives, the I/O device sets a bit within the register. 

Peripheral devices are external hardware that is connected to a computer through a port like USB. Command types on peripherals include mice, keyboards, printers, monitors, and network adapters. 

### Networking
WAN: Wide Area Networks include networks that span large distances. These include cell networks or country-wide networks.

LAN: Local Area Networks include networks that span short distances. Generally, LANs are used within organizations or in personal networking contexts like in an apartment or house.

Topology: The way in which parts of a network are arranged and connected.

A router is a networking device that forwards packets of data between networks. Routers use routing tables to determine the best path for data to travel from source to destination. 

### Scripting
.bat: files that run in CMD within Windows

Del command: deletes a file. Doesn’t check with the user if the file is important which can lead to major problems if you don’t know what you’re doing.

Powershell: similar to CMD, it is a way to interact with your computer by entering text commands.

Bash scripting refers to writing scripts using the Bash programming language which is the default language for many Unix-like operating systems which includes Linux and macOS.

### Linux
UNIX: Uniplexed Information and Computing Service which was the precursor to Linux.

Linus Torvalds: He wrote the original Linux kernel for a project in college due to UNIX costing 5k.

Distributions: Versions of Linux that have built upon the original kernel to be more user-friendly or fulfill a specific purpose. 

A kernel is the core component of every operating system. It manages system resources, provides essential services, and allows for communication between hardware and software.

### Security
Vulnerability: A weakness in a system that can be exploited by a hacker.

Authentication: Uses knowledge only the person who is the owner of an account or system would know to log in. Biometrics are also often used as authentication.

Misconfigurations: Settings may not be compatible with an environment, changes might be made that make a system weaker to attacks, permissions could be incorrect, etc.

Encryption is the process of encoding data in a way so that only authorized users can access it. Encryption algorithms use cryptography to transform data in a way that only after decryption can it be read. 


### Digital forensics
Forensic Science: The use of scientific methods or expertise to investigate crimes or examine evidence that might be presented in a court of law. 

Evidence: In the realm of Digital forensics, devices like Phones, Data networks, Servers, Wifi connections, and cameras are used as evidence as the data on them can be extracted and/or looked at to try and solve a crime.

Civil Investigation: Investigations are done for court cases that look at electronic communication and digital documents.

Forensic imaging is the process of creating a copy of a storage device for forensic analysis. This preserves the original evidence and allows for more approaches to be carried out.

