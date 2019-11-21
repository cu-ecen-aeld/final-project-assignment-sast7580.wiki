# Basic Information

**Associated Issue:** [Kernel Transfer (BBB)](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/issues/2)

**Kernel Transfer Implementation (for BBB):**

This section explains how the Beaglebone Black hardware platform was set up for use. The following basic steps were followed in addition to the detailed general guidelines provided in the [repository](https://github.com/cu-ecen-5013/buildroot-assignments-base.git) used as a reference:

1. Pulled the updated buildroot files from the reference repository for implementing the buildroot root filesystem on the BBB hardware platform.
2. Built the sdcard.img image file using the build.sh script which would be flashed on an SD card for running it on the BBB.
3. Used [Rufus](https://rufus.ie/) as a tool to flash the sdcard.img file to the SD card.
4. Booted the BBB hardware platform from the SD card.
5. Connected the BBB device with the computer using an FTDI cable and with the use of a terminal emulator software (e.g. Tera Term).

**Validation:**

The kernel transfer issue was successfully completed and the following points can be tested to validate the completion:

1. The BBB hardware platform successfully boots from the SD card which is flashed with the sdcard.img file stored in the /buildroot/output/images/ directory of the buildroot repository (Branch - hw-beaglebone-black).
2. The BBB hardware platform can run a similar instance as the QEMU with three modules being listed when the "lsmod" command is executed. The listed modules are: hello, scull, and aesdchar.
3. Running the "dmesg" command will return all the system startup statements along with the ones added to the installed module driver files testifying the name and GitHub account associated with the owner of the driver files.