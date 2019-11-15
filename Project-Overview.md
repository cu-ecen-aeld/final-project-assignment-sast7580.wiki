# Overview
The purpose of this project is to make a remote security implementation for a plant monitoring and control system that adds employee permissions and access to physical buildings.  A request for building access will be sent by the employee and will include their badge RFID as well as their fingerprint.  This information will be added to a database to track employee access as well as allowed hours of access.  The database can be searchable for any employees in the various buildings.

# Target Build System
The target build system for this project will be Buildroot.

# Hardware Platform
The hardware platform to be used will be Beagle Bone Black.  The Linux kernel will be flashed to an SD card after initial testing completed using Qemu.

Two Beagle Bone Black boards will be requested from the department for use in this project.

# Open Source Projects Used
The current known open source projects to be used are ones already used in assignments: Linux, Buildroot.

# Previous Assignment Content
The previous assignment content to be utilized in this project will be the aesdchar driver.

# New Content
New content to be covered in this assignment will be fingerprint scanner implementation, RFID scanner implementation, and GSM implementation.  All these items have not been mentioned in class, but will be based off of previous module creation.

!!TODO!! Add in if the project with another course... need the specific portions of the project which will be specific to the AESD course

# Source Code Organization !!TODO!!
The Buildroot Repository will be hosted at [Buildroot Repository](https://github.com/cu-ecen-5013/final-project-assignment-sast7580) and the Source Application Repository will be hosted at [Source Application Repository](https://github.com/cu-ecen-5013/final-project-assignment-MacRush7).

# Group Overview
The project is separated between the two team members listed below.  The project organization and separation of tasks can be found in the schedule page.

# Team project members:
Rushi Macwan: [RFID Module](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/issues/1) and [Local MySQL Database](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/issues/6).

Sarah Stephany: [Fingerprint Module](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/issues/4) and [Buzzer](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/issues/3).

# Schedule Page
[Schedule Page](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/wiki/Final-Project-Assignment-Schedule-Page)