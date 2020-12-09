# Week 2 Readings
## Processor Overview
* The cpu, or processor, of a computer is the most important motherboard chip. It helps execute instructions, perform calculations, and coordinate operations.
* The motherboard also has chips that are designed to work with different types of processors
* The main manufacturers for cpu's today are Intel, Motorola, VIA, Samsung, NVIDIA, Apple, Qualcomm, and AMD. For desktop computers Intel and AMD are the two main manufacturers for desktop computers and laptops. The other manufacturers aim towards mobile devices.
## Processor Basics
* A processors speed is measure by gigahertz. One Hz(hertz) is one cycle per minute, Hz is a measurement of cycles per minute. 
### Buses
* There are electronic lines called buses that are used to transport data. In the CPU, these lines are known as an internal data bus or system bus. They are made up of individual lines. In today's CPU's tend to have 64 or 128 individual lines. 
* To communicate with the entire computer and other external i/o devices, the CPU uses an external data bus. 
### ALUS
* To do calculations and comparison logic, the CPU has a special component called the arithmetic logic unit that does the job. It connects to the registers, control unit, and internal buses. 
* The control unit manages activities inside the processors. The I/O unit manages outgoing and incoming data in the CPU. The registers serve as a high speed storage and store data before the bits are processed.

### Processing Data
* Each letter is represented by eight 1s and 0s.The greater number of lanes in a CPU, the faster data can be processed.There are also smaller internal buses used to divide the data even more to make the processing faster. 
* The can be pushed past its limits to provide more processing power. 
## Cache
* Cache memory is a fast memory used to increase the speed of a processor. L1 and L2 cache are usually found in the CPU or its housing. L3 cache can be found on the motherboard or in some high performance CPU's.
## Clocking
* A computer generates a clock signal used to control the 1s and 0s coming to and from the CPU. Data is sent 4 times in one clock cycle.
## Graphics Processing Unit (GPU)
* The GPU provides better performance with video. It can either be integrate on a CPU (iGPU), or it can be an external video card.
## Processor Cooling
* The CPU can overheat, so to combat this, we can use cooling to reduce the heat. This can either be through a heat sink and fan or liquid cooling. When installing the cooling, thermal paste is used to absorb heat from the CPU. 
## Chipset 
* Chipsets work together to process data or allow certain features. 
# Week 3 Readings
## Overview
* There are two main types of memory, RAM(Random Access Memory) and ROM(Read Only Memory)
* RAM is volatile, which means data all data is deleted once there is no more power. And ROM is non-volatile which means all data remains if the power is removed. 
* There are two types of RAM, DRAM and SRAM. DRAM is slower because it has to refresh itself. SRAM, or cache, holds the most frequently used data on a system. 
## Memory Installation
### Module Type
* There are 3 main memory module types, DDR, DDR2, DDR3, and DDR4. The higher the number the faster the speeds and the amount of voltage needed to operate.
* DDR has 184 pins, DDR2 and 3 have 240 pins, and DDR4 has 288 pins
### Memory Features
* There are 10 memory features. They are parity, non-parity, ECC, unbuffered memory,buffered memory, SPD, single/double sided memory, dual voltage memory, and XMP
## Window Disk Caching
* Virtual memory allows the computer to use the hard drive like RAM. A paging file is what allows applications to use the hard drive as RAM.
## Monitoring memory usage
* The task manager has a performance utility feature that allows you to see all performance information of your current memory.
## Flash Memory
* Flash memory is a nonvolatile solid state memory that is responsible for holding data when the computer is off. It is used as a replacement for the bios chip.
## Guiding Questions
* 1. My personal computer as of now would need a smaller page file because I just used my laptop for school work. I am not running any big programs
* 3. I think it would be a good idea to replace spinning disk drives with flash drives because it would minimize the read and write time of spinning disk drives.
# Week 4 Readings
## Storage Device Overview 
* Storage devices are the components responsible for storing all of the computers data. Optical, flash, and magnetic media are all mediums used to store data. Cloud storage allows users to store data via the internet and it connects the user to a company's data servers.
## Hard Drive Overview
* A popular device for storing data is hard drives. They can be used internally or externally.
* It holds more memory than flash drives and its capacity goes into the terabytes.
* Hard drives use magnets to read and write data. It is made up of disks called platters, and an actuator arm that reads and writes the data on sections called tracks.
## SSD Overview
* Another popular device that either uses DRAM or nonvolatile flash memory to store data. It does not have any moving parts like the hard drive hence the name solid state drive.
## Hard Drive Interfaces
* Most popular interfaces are IDE, EIDE, and SATA. IDE and EIDE are most common for home and office computers. SATA are also used in laptops and PC's.
## Hard Drive Preparation
* A cluster is the minimum amount of spaced reserved for one file and is compiled of different sectors.The OS is responsible for setting aside one cluster for every file.
## Fault Tolerance
* RAID(Redundant Array of Independent Disks) is a drive array that uses two or more drives for both speed and redundancy. There are 5 levels that offer different speed and redundancy.
# Week 5 Readings
## Design Overview
* Designing computer parts involves a certain process of thinking. Benjamin Bloom created the Bloom's taxonomy. It begins with remembering, then understanding, applying, analyzing, evaluating, and finally creating.
## Computer System Design
* There are many uses for a computer and depending what the user wants the computer for, there are many different configurations to choose. Computer uses can vary from gaming to office and even network storage.
## Motherboard and Associated Component Design
* The motherboard and CPU are made with each other in mind. Specific motherboards are only compatible with certain CPU's and vice versa. If you purchase an intel CPU you will need an intel motherboard to go along with that.
## Storage subsystem Design
* The two most popular storage devices, SSD and HDD, both have different features. They vary from speed, size, cache amount, power connections, and even data connections.
## Troubleshooting Overview
* In order to troubleshoot a problem in your computer it is best to follow steps. This will help you to formulate an idea as to why the problem is occurring. First step is to identify the problem, then create a theory as to why the problem is occurring, followed by testing the theory, creating a plan and solution, ensure functionality, and document data.
## Guiding Questions
* 1. The three most important components to think about is the motherboard, CPU, and p\. If I was building a computer for another family member I would think about the motherboard, CPU, and RAM.
* When I last troubleshooted my computer I did follow the steps. I learned about this process before and it has always stuck with me as it is the most efficient way of troubleshooting.  
# Week 6 Readings
## Computer Management Console
* The computer management console holds tools called snap-ins that are used to maintain a computer. 
* The three main tool categories are system tools, storage, and Services and Applications.
## Managing Services and Applications
* Common options under Services and Applications are telephony, WMI control, services, and indexing services. 
* A service is an application that can be started using the Services and Application window or started when the computer boots up.
## Overview of the Windows Boot Process
* After a computer boots up and has done the POST, it looks for an OS. You can boot using an internal hard drive partition, optical disk, external hard drive, or a network boot.
* The system volume is the drive partition that has the files needed to load the OS. The boot volume is the drive partition that has the OS files. These can both be on the same drive partition.
## Recovery Console
* The recovery console is used to access various tools used to troubleshoot an OS that is not booting or functioning properly.
## Advanced Boot Options/Startup Settings Menu
* You can use the Advance Boot Options menu when windows does not boot properly. Some of the tools included are Last Known Good Configuration, Safe Mode, Windows Recovery Environment, and Startup Repair.
## System Configuration Utility
* This utility allows you to disable one or more startup startup programs and services via the msconfig command.
## Task Manager
* Task manager is a utility that allows you to see what applications are loaded into the memory, processes that are running, processor usage, and memory details.
* Task manager is commonly used to kill an application after it has stopped responding.
## Guiding Questions
* 1. I think a shared folder wouldn't help with my day to day tasks because I do not need to share many files as I do a lot of individual work. And there are easier ways to share work now especially via a cloud service such as google drive.
* Windows task manager is a useful tool because it allows you to forcefully quit an application after it has not responded. This saves all that time waiting for the computer to resolve the issue and having it just tell you the program is not responding. I have used it in the past to record the memory usage and see if there was a program using too much memory. 
# Week 8 Readings
## Guiding Questions
* 1. For a keyboard, I think the best I/O method would be serial because it just needs to input the keys being typed. 
* 2. I think serial transmission would be better when communicating longer distances because all the packets will be delivered one bit at a time which lowers the risk of packet loss.
# Week 9 Readings
## System Utilities
* A system utility software is specialized software that allows the user to preform maintenance tasks. These utilities range from file manager, image viewer, and disk cleanup to screen savers, file compression, and media player.
## Networking Overview
* A network is a group of 2 or more devices that are able to communicate and share data between each other. The different types of networks are PAN, LAN, MAN, WAN, WLAN, WWAN, and WMN.
## Network Topologies
* A network topology is how the physical network is wired or connected. There are 6 topologies used in networking, star, extended star, hierarchal, ring, bus, and mesh topology. Larger networks may have a combination of either of these topologies to fit their needs as an organization. 
## OSI Model
* The International Organization for Standardization (ISO) created a model for network communication. This model is known as the OSI model (Open Systems Interconnect). This was the model that was replaced by the newer TCP/IP model. It is the standard for sending data over a network. It follows a specific order from the bottom to top starting with the physical layer, followed by data link, network, transport, session, presentation, and finally the application layer.  
## TCP/IP Model
* The TCP/IP (Transmission Control Protocol/Internet Protocol) model is the new standard for internet communication and how data is sent over a network. The TCP/IP is a suite of protocols meaning it includes more than 1. It includes protocols such as TCP, IP, HTTP, FTP, and DHCP. 
## Network Addressing
* In a network, there are two main types of address used, MAC and IP addresses. 
* MAC addresses are unique to every device. It has 48 bits where the first 24 represent the manufacturer, and the last 24 are the devices physical address. It is also known as a layer 2 address or physical address.
*IP addresses are used as logical address for devices and they either have an IPv4 or IPv6 address. The IPv4 address has 32 bits while the IPv6 has 128 bits in hexadecimal. 
## More IPv4 Addressing
* An IP address can be broken up into the network and host number. The network number identifies which network the device is on. The host address represents the device itself. There are three classes of IP addresses, class A, B, and C.
## Network Troubleshooting 
* There are certain commands we can use to troubleshoot. Some commands are ipconfig, ping, tracert, nslookup, net, and netdom. They each vary in purpose but overall can help you troubleshoot a network problem. 
## Guiding Questions
* 1. I would classify Champlain's network as a CAN because as the name says, it is a campus area network. 
* 2. To describe a network I would use the OSI model because it is more specific in its steps so you get an overall idea of what happens physically.
* 3. If Champlain had a class A network there would be able to have a lot more devices that can connect their network. A downside is that along with a bigger network, there as to be an upgrade in security which means more money will be needed to operate the network securely. 
# Week 12 Readings
* 