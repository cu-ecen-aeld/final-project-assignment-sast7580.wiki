# Overview

**Abstract:**

The work done for ECEN 5013 AESD Final Project, involved developing application source and driver support for a node running Buildroot. In this project, we have used Raspberry Pi as the hardware platform to support implementation of the application source and drivers. We were successfully able to work with Raspberry Pi running a Raspbian image and had issues running the same application source on a Raspberry Pi running Buildroot. The project implementation details can be found below.

**Goals & Objectives:**

The goal of this project was to design a custom Linux kernel node (running Buildroot) which was Raspberry Pi in our case. The node would provide features for security implementation for a plant monitoring and control system. The system would allow users to be authenticated by interacting with fingerprint and RFID/NFC sensors. At the same time, the system would generate alerts for failed authentication attempts. A local database implementation would keep track of the alerts generated and would timestamp the alerts for information purposes.

> Please Note: This proposed project spans across three different courses in the ESE program: ECEN 5013-002 Advanced Embedded Software Development, ECEN 5783 Embedded Interface Design and ECEN 5833 Low Power Embedded Design Techniques. Prior permission from the course instructors had been requested before attempt to connect the project work.

> The high-level and general [Architectural Diagram](https://github.com/MacRush7/eid-super-project/blob/master/Project%20Breakdown/Project-4/Architecture%20Diagram.png) and [UML Sequence Diagrams](https://github.com/MacRush7/eid-super-project/blob/master/Project%20Breakdown/Project-4/UML%20Sequence%20Diagram.png) that were created for ECEN 5783 have been added here **_purely for informational purposes_** and the work is duly credited here as it was completed in ECEN 5783.

The **block diagram** for the AESD-specific portion of this project can be seen below:

![AESD Block Diagram](https://github.com/cu-ecen-5013/final-project-assignment-MacRush7/blob/master/aesd-block-diagram.png)

For the AESD scope of this project, the following efforts have been made towards the project goals:

1. Linux kernel transfer to the hardware platform (for Raspberry Pi)
2. Application source for a buzzer module
3. Application source for a fingerprint sensor
4. Application source for an RFID sensor
5. Application source for an NFC sensor
6. Application source for a local MySQL database

For a more detailed outline of the workflow this semester, please refer to our [Schedule Page](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/wiki/Final-Project-Assignment-Schedule-Page).

**General Project Implementation Details:**
 
# Target Build System

The target build system for this project will be _**Buildroot**_.

# Hardware Platform

The hardware platforms that was used in this project is a _**Raspberry Pi**_.

# Open Source Projects Used

The current known open source projects to be used are ones already used in assignments: _**Linux custom kernel, Buildroot build system**_.

Apart from these necessary elements, we are looking forward to utilize, refer and enhance the open-source projects available at the below links:

**Open source project references:**

| Hardware Interface   | Open-source project reference links                                 | Packages to be included | Implementation Details |
| -------------------- | ------------------------------------------------------------------- | ----------------------- | ------------ |
| BBB - Buzzer             | References: [1]() | NA | [Page]() |
| BBB - Fingerprint sensor             | References: [1]() | NA | [Page]() |
| BBB - RFID sensor             | References: [1](http://papermint-designs.com/community/node/394), [2](http://papermint-designs.com/community/node/218), [3](https://github.com/ondryaso/pi-rc522/blob/master/README.md), [4](https://github.com/farm2440/rfid), [5](https://github.com/farm2440/rfid), [6](https://pimylifeup.com/raspberry-pi-rfid-rc522/) | NA | [BBB - RFID sensor Implementation](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/wiki/BBB---RFID-Sensor-Implementation) |
| BBB - GSM module             | References: [1]() | TBD | [Page]() |
| BBB - MySQL DB             | References: References: [1](https://mariadb.com/kb/en/library/cross-compiling-mariadb/), [2](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html?highlight=linker#cross-compiling-for-linux), [3](https://elinux.org/images/2/27/Buildroot.pdf) | MySQL Server Package [[Reference]](https://bootlin.com/pub/conferences/2014/elc/petazzoni-buildroot-whats-new/petazzoni-buildroot-whats-new.pdf) | [MariaDB Documentation](https://mariadb.com/kb/en/library/cross-compiling-mariadb/) | MySQL Server Package [[Reference]](https://bootlin.com/pub/conferences/2014/elc/petazzoni-buildroot-whats-new/petazzoni-buildroot-whats-new.pdf) | [BBB - MySQL (MariaDB) Implementation](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/wiki/BBB-MySQL-(MariaDB)-Implementation) |
| BBB - R-Pi Interface             | References: [1]() | TBD | [Page]() |

# Previous Assignment Content

The previous assignment content to be mostly utilized in this project will be the _**"aesdchar" device driver**_. Apart from that, all major development can be said to be designed with the same philosophy as the aesdchar device driver.

The character driver implemented for the class assignments will be helpful here in understanding the interactions of the hardware device (e.g. a fingerprint sensor) with the system kernel. By that, it is meant that in general, the device will be interacting with the BBB in the user-space and ultimately, the user-space program would interact with the kernel using a device file. This way, we plan on to touch some of the concepts learnt from class assignments and hope to implement it in the final project. With time, this page will change since we are still exploring how different hardware devices can be interfaced with the BBB.

# New Content

New content to be covered in this assignment will be writing device driver modules for the following elements:

1. Buzzer
2. Fingerprint sensor
3. RFID sensor
4. NFC module
5. MySQL local database

All these items have not been mentioned in class, but will be based off of previous module creation.

**Please see the _Implementation Details_ column in the "Open-source Projects Used" section for further details on how we plan to implement every issue that has been added to the project.**

# Source Code Organization

The Buildroot build system will be hosted at [Buildroot repository](https://github.com/cu-ecen-5013/final-project-assignment-sast7580).

The relevant application sources will be hosted at [Source Application Repository](https://github.com/cu-ecen-5013/final-project-assignment-MacRush7).

# Group Overview

The project is separated between the two team members listed below.  The project organization and separation of tasks can be found on the [Schedule Page](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/wiki/Final-Project-Assignment-Schedule-Page).

In general, from a high-level point of view, both the team members are associated with writing separate device drivers for the sensor modules that will be integrated in this project with the larger picture of the project as provided in the Overview section.

# Team project members

Rushi Macwan and Sarah Stephany

# Schedule Page Link

[Schedule Page](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/wiki/Final-Project-Assignment-Schedule-Page)