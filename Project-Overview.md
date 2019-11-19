# Overview

**Abstract:**

_The proposed final project idea for the ECEN 5013 Advanced Embedded Software Development (AESD) has been built around the simple notion and philosophy of integration of IoT (connected devices) with the cloud across a huge area (i.e. an Industrial Manufacturing Plant). The prime inspiration behind this project is the fact that the end-user has control over the workplace – where critical data (e.g. number of employees working inside the plant at a specified point in time) can be traced. That said, the second inspiration revolves around the very idea that the user has the freedom to monitor and control the plant activities – probably from anywhere across the globe – as long as the user is connected to the internet or has a cellular network. Moreover, the design and objectives of this project are proposed with the premises that the user or the workplace may not have a consistent supply of internet services (assuming that are intermittent service breakdowns). Given that, it is highly critical of the system ends to meet consistently with the persistent data that rests on the cloud and the same for the data image that exists locally. Synchronization primitives in coherent merger with the buildup of cloud networking will allow the user to monitor/control the workplace._

**Goals & Objectives:**

_The purpose of this project is to make a remote security implementation for a plant monitoring and control system that adds employee permissions and access to physical buildings.  A request for building access will be sent by the employee and will include their badge RFID as well as their fingerprint.  This information will be added to a database to track employee access as well as allowed hours of access.  The database can be searchable for any employees in the various buildings._

This project will consist of three basic domains:

1. Remote Operator Side Development (will be done in ECEN 5013)
2. Industrial Plant Side Development (will be done in ECEN 5833)
3. AWS Cloud Interface (will be done in ECEN 5783)

The remote operator side is under the focus of the project development for this class. It will showcase a secure way of allowing a remote operator to enter the virtual system to monitor the activities on the industrial plant side via robust and secure connections through the cloud interface. Under circumstances of limited connectivity, a secondary cellular interface will provide the appropriate communication between the two sides via simple messaging and e-mailing services. 

> Please Note: This proposed project spans across three different courses in the ESE program: ECEN 5013-002 Advanced Embedded Software Development, ECEN 5783 Embedded Interface Design and ECEN 5833 Low Power Embedded Design Techniques. Prior permission from the course instructors has been requested before considering an integration of this project outside the scope of ECEN 5013 AESD. A clear work breakdown will be established highlighting the unique contribution made specific to each class and each team member. 

> The above abstract has been directly borrowed from the one created for the ECEN 5783 Embedded Interface Design which can be found at this [GitHub Repository](https://github.com/MacRush7/eid-super-project.git).

> The high-level and general [Architectural Diagram](https://github.com/MacRush7/eid-super-project/blob/master/Project%20Breakdown/Project-4/Architecture%20Diagram.png) and [UML Sequence Diagrams](https://github.com/MacRush7/eid-super-project/blob/master/Project%20Breakdown/Project-4/UML%20Sequence%20Diagram.png) that were created for ECEN 5783 have been added here **_purely for informational purposes_** and the work is duly credited here as it was completed in ECEN 5783.

The **block diagram** for the AESD-specific portion of this project can be seen below ([original source](https://github.com/MacRush7/eid-super-project/blob/master/Project%20Description/Super-Project%20Proposal/EID%20Super%20Project%20v1.jpg)):

![AESD Block Diagram](https://github.com/cu-ecen-5013/final-project-assignment-MacRush7/blob/master/AESD-specific%20Block%20Diagram.png)

For more ECEN 5013 AESD specific technical details of the project, please refer to the below sections.

**AESD specific project technical details:**

From the AESD specific implementation perspectives of the project, a major part of the effort will go into the design and development of a remote and secure operational execution for an Industrial Plant Monitoring and Control System. The project goals revolve around building a custom Linux Kernel with I/O modules (i.e. supported Linux device drivers) that will allow for interactions with the operator and the cloud interface.

For the AESD scope of this project, the following activities will be performed (tentatively throughout the remainder of the semester):

1. Linux kernel transfer to the hardware platform
2. Design of a module for buzzer
3. Design of a module for fingerprint sensor
4. Design of a module for an RFID sensor
5. Design of a module for a GSM Module
6. Inclusion of a local MySQL database
7. Bluetooth connectivity with a local node that will talk with the cloud interface (tentative)

For the exact specification of the sensor modules to be used beyond the use of the specific hardware platform (_**BeagleBone Black**_), please refer to this list of [components](https://github.com/MacRush7/eid-super-project/blob/master/Project%20Description/Super-Project%20Proposal/Component%20Specifications.pdf) that contain AESD specific list of components as well.

For a more detailed outline of the workflow this semester, please refer to our [Schedule Page](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/wiki/Final-Project-Assignment-Schedule-Page).

# Target Build System

The target build system for this project will be _**Buildroot**_.

# Hardware Platform

The hardware platform to be used in this project is _**Beagle Bone Black**_.  The Linux kernel will be flashed to an SD card after initial testing is completed using QEMU.

**Two Beagle Bone Black boards** are borrowed from the department for use in this class for this project.

# Open Source Projects Used

The current known open source projects to be used are ones already used in assignments: _**Linux custom kernel, Buildroot build system**_.

Apart from these necessary elements, we are looking forward to utilize, refer and enhance the open-source projects available at the below links:

**Open source project references:**

| Hardware Interface   | Open-source project reference links                                 | Packages to be included | Implementation Details |
| -------------------- | ------------------------------------------------------------------- | ----------------------- | ------------ |
| BBB - Buzzer             | References: [1](), [2](), [3](), [4](), [5]() | NA | [Page]() |
| BBB - Fingerprint sensor             | References: [1](), [2](), [3](), [4](), [5]() | NA | [Page]() |
| BBB - RFID sensor             | References: [1](http://papermint-designs.com/community/node/394), [2](http://papermint-designs.com/community/node/218), [3](https://github.com/ondryaso/pi-rc522/blob/master/README.md), [4](https://github.com/farm2440/rfid), [5](https://github.com/farm2440/rfid) | NA | [BBB - RFID sensor Implementation](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/wiki/BBB---RFID-Sensor-Implementation) |
| BBB - GSM module             | References: [1](), [2](), [3](), [4](), [5]() | TBD | [Page]() |
| BBB - MySQL DB             | References: [1](), [2](), [3](), [4](), [5]() | MySQL Server Package [[Reference]](https://bootlin.com/pub/conferences/2014/elc/petazzoni-buildroot-whats-new/petazzoni-buildroot-whats-new.pdf) | [Page]() |
| BBB - R-Pi Interface             | References: [1](), [2](), [3](), [4](), [5]() | TBD | [Page]() |

_GradingComment: I'm looking for more detail here than "Linux custom kernel" or "Buildroot build system" and looking for the components you are planning to add to your buildroot build.  For instance, it looks like you plan to add the mysql package, so you should list that here.  See related comments below._

# Previous Assignment Content

The previous assignment content to be mostly utilized in this project will be the _**"aesdchar" device driver**_. Apart from that, all major development can be said to be designed with the same philosophy as the aesdchar device driver.

The character driver implemented for the class assignments will be helpful here in understanding the interactions of the hardware device (e.g. a fingerprint sensor) with the system kernel. By that, it is meant that in general, the device will be interacting with the BBB in the user-space and ultimately, the user-space program would interact with the kernel using a device file. This way, we plan on to touch some of the concepts learnt from class assignments and hope to implement it in the final project. With time, this page will change since we are still exploring how different hardware devices can be interfaced with the BBB.

_GradingComment: I don't completely understand how the aesdchar device driver will be used/useful for the purposes described here.  Please see comments below._

# New Content

New content to be covered in this assignment will be writing device driver modules for the following elements:

1. Buzzer
2. Fingerprint sensor
3. RFID sensor
4. GSM module
5. MySQL local database
6. Bluetooth interface between BBB and R-Pi (that connects with the cloud)

_**Please Note: Under circumstances where we run short of time for completing the project, we would resort to use a UART connection between the BBB and R-Pi.**_

All these items have not been mentioned in class, but will be based off of previous module creation.

**Please see the _Implementation Details_ column in the "Open-source Projects Used" section for further details on how we plan to implement every issue that has been added to the project.**

_GradingComment: For Items 1-3 I would expect you will be writing user space code which interacts with GPIO or appropriate sensor interfaces, and leveraging existing open source projects you should add to the open source section.  I'd suggest adding some high level detail about how you plan to do this.  For item 4 I also expect you'll need to be using an open source driver and possibly some open source userspace code you can identify and link to the open source components list. You need to make sure you understand how/if this is possible with the hardware you are proposing. For item 5 you should add some type of detail about the software application which will be configuring and using the database.  There's a reference to "Python" in the block diagram.  Does this mean you plan to write python code for the RPi Operator block?  Will this code be running as a service?  For item 6 again you'll need some open source bluetooth drivers added to your image and probably some open source userspace software to setup a bluetooth endpoint, possibly invoked by scripts or applications you write.  Please add more details about the direction there.  You'll need both a BLE client and BLE server I presume.  I also don't completely understand how the bluetooth interface would connect with the cloud.  It seems like you need some other interaction providing network connectivity to the WWW._

# Source Code Organization

The Buildroot build system will be hosted at [Buildroot repository](https://github.com/cu-ecen-5013/final-project-assignment-sast7580).

The relevant application sources will be hosted at [Source Application Repository](https://github.com/cu-ecen-5013/final-project-assignment-MacRush7).

# Group Overview

The project is separated between the two team members listed below.  The project organization and separation of tasks can be found on the [Schedule Page](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/wiki/Final-Project-Assignment-Schedule-Page).

In general, from a high-level point of view, both the team members are associated with writing separate device drivers for the sensor modules that will be integrated in this project with the larger picture of the project as provided in the Overview section.

# Team project members

Rushi Macwan: [RFID sensor](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/issues/1) and [Local MySQL Database](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/issues/6).

Sarah Stephany: [Fingerprint sensor](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/issues/4) and [Buzzer](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/issues/3).

Combined efforts: [GSM Module](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/issues/5), [BBB - RPi Interface](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/issues/8), [Project Integration & Testing](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/issues/7) 

_**Please Note: For combined efforts, individual set of sub-tasks will be established as we make progress towards the associated sprints.**_

_GradingComment: Who is responsible for the GSM module and bluetooth interface development work?_

# Schedule Page Link

[Schedule Page](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/wiki/Final-Project-Assignment-Schedule-Page)