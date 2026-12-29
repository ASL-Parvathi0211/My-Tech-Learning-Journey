# Internal Computer Components
## Motherboard (mainboard)
  - A motherboard is the main printed circuit board, or PCB, in computers and other expandable systems.
  - Motherboards contain significant subsystems, such as the chipset's input/output and memory controllers, interface connectors, and other components integrated for general use.
  - Motherboards allow communication among many crucial electronic components, such as the central processing unit (CPU) and memory.
  - And motherboards also provide communication pathways for peripherals such as keyboards and other components.

  - ChipSet
    - A chip set is a set of electronic components in an integrated circuit. That manages data flow among the processor, memory, and peripherals.
    - A chipset has two parts, the northbridge and the southbridge, which manage communications among the CPU and other parts of the motherboard.

  - Northbridge
    - A northbridge chip, or host bridge, is one of the two chips in the core logic chip set on a motherboard.
    - Unlike the southbridge chip, the northbridge chip connects directly to the CPU via the front-side bus and performs high-performance tasks.

  - Southbridge
    - The Southbridge chip, the second chip of the chip set, generally implements slower-performance tasks.
    - And a Southbridge chip is usually not directly connected to the CPU.

What is a bus?
  - A bus is a high-speed internal connection embedded as printed circuits on the motherboard.
  - A bus sends control signals and data among the CPU and other internal components. It’s like the information superhighway of the computer.
  - A front-side bus is a computer communication interface that carries data between the CPU and the memory controller hub, or the northbridge.

  - Sockets
    - A socket is the array of pins and the securing mechanism that hold a processor in place and connect the processor to the motherboard.
    - Socket pin connections differ depending on which generation of CPU your motherboard supports.

  - Socket arrays
    - Pin Grid Array (PGA)
    - Older sockets use a pin grid array (PGA) that uses short, stiff pins on the CPU that align with the holes on the socket. When installing a CPU, do not force the CPU into the socket. If the CPU and socket are correctly matched, the CPU should fit.

  - Land Grid Array (LGA)
    - Newer motherboard sockets, called land grid arrays (LGAs), have built-in pins, and the CPUs have contact points on them.

## Power connectors
  - A power connector is a device found on a motherboard that allows an electrical current to pass through it to provide power to a device.
  - Not all power connectors look alike.
  - An ATX-style connector is one of the larger power connectors inside a computer.
  - These connectors join the power supply to the motherboard.

## Data Processing and Storage
  - Central Processing Unit (CPU)
  - The CPU is a silicon chip in a special socket on the motherboard.
  - CPUs contain billions of microscopic transistors on a single computer chip.
  - These billions of transistors enable the computer calculations needed to run programs available in your system’s memory.
  - A 32-bit CPU is a processor architecture that can transfer 32 bits of data per clock cycle. Think of a 32-bit CPU as a two-lane information highway. Thirty-two-bit processors are found in laptops, workstations, and servers.
  - A 64-bit CPU is comparable to a four-lane information highway, enabling twice the amount of data to move compared to a 32-bit CPU. Sixty-four-bit processors are also found in laptops, workstations, and servers.

## Memory (RAM)
  - Random-access memory, or RAM, temporarily stores working data and machine code.
  - Because RAM is volatile, any data existing in RAM is lost when power is terminated. RAM is cold pluggable or cold swappable. Cold pluggable or cold swappable means that the hardware is off or that the hardware is in a state of being without power. RAM speeds are measured in megahertz (MHz), or millions of cycles per second. Currently, RAM speeds can range from 1333 MHz to 2133 MHz.
  - RAM is available in several forms of varying speeds and storage capacities, depending on your type of motherboard and needs.

## Types of memory
  - The memory you use depends on your motherboard type. Common forms of memory include the following:
  - Dynamic random-access memory (or DRAM) stores each bit of data in a memory cell, usually consisting of a tiny capacitor and a transistor.
  - SDRAM, or synchronous dynamic random access memory, is a form of DRAM semiconductor memory that can run faster than DRAM.
  - Double Data Rate Synchronous Dynamic Random-Access Memory, or DDR-SDRAM, is faster than SDRAM because it fetches data twice per clock cycle. Double Data Rate 3 Synchronous Dynamic Random-Access Memory, known as DDR3 SDRAM, is faster than DDR S-DRAM. Double data rate fourth generation, or DDR4, is a faster, more reliable replacement for DDR3 SDRAM that uses less power.
  - And small outline Dual Input Memory Module (SO-DIMM) chips are commonly used in notebooks since there is a lack of space. SO-DIMM slots take half the space of desktop slots, but they draw more power.

## Memory Slots
  - A memory slot holds a RAM (random access memory) stick in place on a computer’s motherboard. Only memory chips can fit into these dedicated slots. Memory slots allow the system to use RAM by enabling the motherboard to communicate with memory.
  - Depending on the motherboard, there will be two to four memory slots (sometimes more on high-end motherboards).
  - The memory slots on the motherboard determine the type of RAM that’s compatible with a computer.

  - Expansion slots
    - Older machines used the original peripheral component interconnect, or PCI, expansion slots. Newer motherboards use PCI Express, known as PCIe.
    - These slots hold expansion cards designed to provide additional features to a computer, such as enhanced sound, memory, high-end graphics, and network interfaces, which can be wired or wireless.
    - The computer’s motherboard determines which additional capabilities are available based on the additional slots.

  - Disk Controllers
    - The disk controller is the circuit that enables the Central Processing Unit (or CPU) to communicate with a hard disk, floppy disk, or other kinds of disk drives. The Integrated Drive Electronics (IDE) disk controller was a standard created for communications between the CPU and hard drives in computers.
    - An IDE controller exists as a small circuit board on the motherboard with chips that guide how the hard disk drive stores and accesses data.
    - Most controllers include some memory that boosts hard drive performance. 

  - BIOS (Basic Input Output System) 
    - The BIOS (Basic Input Output System) manages your computer’s exchange of inputs and outputs, mostly when you’re booting up your computer.
    - Every computer has a BIOS preprogrammed into its motherboard.
    - It’s different than an operating system that can be installed, uninstalled, and updated long after you’ve bought the computer. When your computer is unplugged, the BIOS remains operational and relies on a battery for power. Such batteries exist in laptops and desktop PCs, but they're used more frequently in a laptop because laptops are usually unplugged longer than desktop PCs.
    - You can update a BIOS through a process called flashing. To do this, you’ll need the BIOS version number.

How do I find the BIOS version number?
  - The BIOS’ version number in the System Information window.
  - Windows key + R, Type msinfo32 into the Run box, and press Enter.
  - The BIOS version number is displayed in the BIOS Version/Date field.
  - The directions on how to flash the BIOS differ among motherboard manufacturers, so check the manufacturer’s website for their procedure and proceed with caution. CMOS: Battery and Chip CMOS is short for complementary metal-oxide semiconductor.
  - A CMOS battery is a coin-sized battery, similar to a watch battery, that is installed on the motherboard to power the CMOS memory chip.
  - The CMOS memory chip stores a computer’s hardware settings Like all batteries, CMOS batteries expire.
  - When the battery expires, the system clock resets, and you’ll need to replace the battery to restore the computer’s system time, date, and hardware settings.

## Internal Storage
  - Hard drive Characteristics
Introduced by IBM in 1956, internal hard drives provide:
   1. non-volatile, long-term data storage
   2. fast access time
   3. fast data transfer rates.

## Traditional hard drive technology
  - Platter: Traditional hard drives contain a platter, or disk, with a magnetic surface where data is stored.
  - Spindle: The platter rotates on a spindle, which controls the speed of the platter’s spin.
  - Metallic head: A metallic head floats just above the platter, where it can read and write magnetic data.
  - Actuator arm: The head is at the end of an actuator arm that positions the head to read or write data on the platter.
  - Together, the spindle, actuator arm, and head are controlled to read and write a specific task on the disk.
  - Data that is read or to be written reaches the drive using a combination of power connectors, data connectors, jumpers, and other technologies that trigger the actuator arm.
  - The actuator arm positions the head to read and write data from the disk. Power Connector: The power connector provides power to the hard drive. Data Connector: The data connector provides the connection to pass input and output to the drive.
  - Jumper settings: And in some cases, the drive can be configured with jumpers to enable specific types of settings.

  - IDE and PATA drives
    - 1980 to 2003: Advanced Technology Attachment hard drives, known as ATA drives, including Integrated Drive Electronics (IDE) drives and Parallel Advanced Technology Attachment (PATA) drives, originated in the 1980s and were popular until about 2003.
    - The early ATA drives processed data at 33 megabits per second.
    - Later ATA drives processed data at 133 megabits per second.
    - 2003 to today: serial advanced technology attachment, or SATA, drives. which communicate using a serial cable and bus.
    - Advanced data processing to 1.5 gigabits per second, more than ten times faster than an ATA.
    - Currently, SATA drives can process data at 6 gigabytes per second.

  - SATA Drives
    - SATA drives are available in multiple sizes, known as form factors.
    - SATA drives typically spin at 5400 or 7200 revolutions per minute, or RPMs, with capacities from 250 gigabytes to over 30 terabytes.
    - SATA drives still dominate today's desktop and laptop market.
    - Each SATA port supports a single drive.
    - Most desktop motherboards have at least four SATA ports.

  - SCSI drives
    - 1986: Small Computer System Interface, pronounced "scuzzy" (SCSI) hard drives.
    - SCSI drives were fast, working at 10,000 or 15,000 rotations per minute (RPM). At the time, SCSI drives accessed data much faster than standard

  - ATA drives.
    - 1994: SCSI drives began to be discontinued around 1994 and are no longer used.

  - Solid-state drives
    - 1989: Solid-state drives, known as SSDs, which store data on nonvolatile flash memory, joined the hard drive market in 1989.
    - SSDs provide significantly more reliability and are faster than traditional drives. SSDs operate at speeds of 10 to 12 gigabytes per second.
    - Speeds vary by manufacturer and form factor, and SSD drive capacity ranges from about 120 gigabytes to 2 terabytes.
    - SSDs cost more than equivalent SATA drives. However, SSDs provide significantly more reliability than traditional platter-style hard disk drives.
    - SSDs are also available as external drives and hybrid hard drives.
    - As part of a hybrid drive configuration:
    1. SSD serves as a cache.
    2. The SATA drive functions as the storage disk.
    3. Hybrid drives tend to operate slower than SSD drives.

  - Optical drives:
    - 1992: Compact discs, or CDs, and digital versatile discs, known as DVDs, were invented in the 1960s and came to market in 1992.
    - These drives, like SSDs, provide nonvolatile storage.
    - Optical drives use low-power laser beams to retrieve and write data, encoding data for storage onto the laser disk in tiny pits arranged in a spiral track on the disc's surface. CDs and DVDs Comparison Compact discs (CDs) Digital Versatile discs (DVDs)
    - Capacity: up to 750 megabytes Capacity: 4.7 to 17.1 gigabytes
    - Can be read-only or read/write compatible Can be read-only or read/write compatible CDs are single-sided only DVDs can be single-sided or dual-sided
    - Universal read/write formatting DVDs can be regionally encoded

  - Blue-ray Discs
    - Blu-ray Discs, as media for movies and video games, provide high resolution and digital surround sound content.
    - Blue-ray discs exist in single-sided formats from single-layer up to quad-layer, storing 25 gigabytes per layer.
    - Writable Blu-ray discs also exist in triple-layer 100 GB and quad-layer 128 GB formats. These require BD-XL-compatible drives for writing and reading.
  
  - Expansion Slots
    - Expansion slots, when available on the motherboard, are locations where you can add additional storage capabilities.

## Display and sound cards
  - Video Card
    - A video card is either an expansion card in an empty slot on the motherboard or a chip built into a system’s motherboard.
    - It allows the computer to send graphical information to a video display device such as a monitor, TV, or projector.
    - A video card is alternatively known as a display adapter, graphics card, video adapter, video board, or video controller.

  - Graphics Processing Unit (GPU)
    - A graphics processing unit (or GPU) is a specialized processor originally designed to accelerate graphics rendering.
    - GPUs can process many pieces of data simultaneously, making them useful for machine learning, video editing, and gaming applications.
    - Although GPUs are normally associated with the realistic graphics found in top-quality video games, several industries rely on their powerful processing capabilities.

  - Audio Card
    - An audio card is also known as a sound card.
    - It’s an integrated circuit that generates an audio signal and sends it to a computer’s speakers.
    - The sound card can accept an analog sound (as from a microphone or audiotape) and convert it to digital data that can be stored in an audio file. Conversely, it can accept digitized audio signals (from an audio file) and convert them to analog signals that can be played on the computer’s speakers.
    - On personal computers, the functions of a sound card are usually directly integrated into the motherboard.
    - But for users who desire higher-quality audio, a sound card is a separate circuit board that is plugged into the motherboard.

  - MIDI Controller
    - A MIDI controller is a simple way to sequence music and play virtual instruments on your PC.
    - It works by sending MIDI (Musical Instrument Digital Interface) data to a computer or synthesizer, which then interprets the signal and produces a sound.
    - MIDI controllers are frequently used by musicians.

## Network Interface Card
  - Network Interface card (NIC)
    - A network interface card (NIC) is a hardware component without which a computer cannot connect to a network.
    - It is a circuit board installed in a computer that provides a dedicated network connection to the computer.
    - The card receives network signals and translates them into data that the computer displays. Originally, network controllers were available only as expansion cards that could be plugged into a computer port, router, or USB device.

### Types of Network Card
  - A NIC, or network interface card, provides a connection to a network (usually the internet). Onboard NICs are built into the motherboard.
  - Add-on NICs fit into an open expansion slot on the motherboard.
  - In terms of function, speed, and quality, there’s no significant difference between the types of NICs.

  - Wired and Wireless network cards
    - Wireless NICs rely on an antenna to communicate through radio frequency waves on a Wi-Fi connection.
    - Wired NICs rely on an input jack and wired LAN technology, such as fast Ethernet. Modems
    - On a basic level, your modem gives you access to the Internet. From WiFi routers to mobile devices, the components that make up your home network all speak different digital languages, but your modem is the translator.
    - It translates the signals coming from your Internet Service Provider, or ISP, into an Internet connection for your Wi-Fi router to broadcast.
    - The modem receives information from your ISP through the phone lines, optical fiber, or coaxial cable in your home (depending on your service provider) and converts it into a digital signal.
    - Your router and ISP can’t communicate directly because they speak different languages—or rather, they transmit different signal types. So the modem digitizes those signals and sends the now usable signals to the router. Before you know it, you’re online.

## Cooling and Fans
  - System Cooling
    - Computers generate heat.
    - Excessive heat can damage internal components.
    - You should never operate a computer without ensuring there is a proper cooling system (air or liquid) installed.
    - Central Processing Unit (CPU) coolers are designed to dissipate heat produced by the processor that sits at the heart of your PC.
    - The fans, radiators, and other elements in these cooling components allow the accumulated heat energy to flow away from vital internal parts.

## Cooling Methods
  - There are many cooling methods available.
   1. Passive cooling slows the speed at which a component, such as the processor, is operating.
   2. Active: This approach contrasts with active cooling, which involves using powered fans instead.
  - Fans in the computer case draw cool air through front vents and expel warm air through the back. In this process, the fans are used to dissipate warm air from delicate internal components.
   3. Forced convection: The hot air around an object such as the central processing unit (CPU) is moved away by a fan blowing air across a heat sink.
   4. Thermal paste and a baseplate rest between the water block and CPU to help improve the heat transfer properties.

- Cooling Method:
  1. Heat sink
    - First, add a heat sink compound to fill gaps between the CPU (central processing unit) and other heat-generating components and the mechanical heat sink. Then place the heat sink, which is a passive component made of a conductive metal, over the CPU.
    - Now excess heat is drawn from the CPU through the heat sink to its fins, where a fan blows air to dissipate the excess heat.
    - This method dissipates warm air before it can harm components inside the computer.

  2. Liquid-based cooling:
    - Liquid cooling works very much like a radiator in your car or home.
    - It’s quieter and more efficient than using fans to cool your system.
    - Liquid cooling circulates liquid through “water blocks,” which rest on top of the chip that is being cooled.
  - The relatively cooler liquid circulating through the water block pulls the heat away from the chip, cooling it.
    - The heated fluid is pumped to the radiator, where fans expose it to cold air.
  - The re-cooled fluid is then returned to the water block to be heated, and the cycle repeats.
    - Sometimes liquid cooling is a necessity. PCs used for high-end gaming and places where the ambient temperature is high require augmented cooling measures. Liquid-based cooling methods help in these cases.
