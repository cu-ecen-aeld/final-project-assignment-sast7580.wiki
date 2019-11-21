# Basic Information

**BBB - MySQL (MariaDB) Implementation:**

The [MariaDB webpage](https://mariadb.com/kb/en/library/cross-compiling-mariadb/) presents an exhaustive information on cross-compilation of MariaDB packages and other buildroot packages into the root filesystem by making necessary changes to the menuconfig tool. Buildroot documentation provides a [package for MariaDB](https://github.com/buildroot/buildroot/tree/master/package/mariadb) which is available in the /buildroot/package/mariadb directory.

**Open-source resources:**

The list of open-source resources for interfacing the BBB with the RFID sensor are as follows:

| Hardware Interface   | Open-source project reference links                                 | Packages to be included |
| -------------------- | ------------------------------------------------------------------- | ----------------------- |
| BBB - MySQL DB             | References: [1](https://mariadb.com/kb/en/library/cross-compiling-mariadb/), [2](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html?highlight=linker#cross-compiling-for-linux), [3](https://elinux.org/images/2/27/Buildroot.pdf) | MySQL Server Package [[Reference]](https://bootlin.com/pub/conferences/2014/elc/petazzoni-buildroot-whats-new/petazzoni-buildroot-whats-new.pdf) | [MariaDB Documentation](https://mariadb.com/kb/en/library/cross-compiling-mariadb/) |

# Implementation

The following steps are required to be taken care of for implementing the MariaDB (mysql database) on the BBB using buildroot build system:

1. In the menuconfig, enable "Enable C++ Support" first under "Toolchain". 
2. After C++ is enabled, MariaDB is an option under "Target Packages" ->"Libraries" -> "Databases" -> "mysql support" -> "mysql variant" -> "mariadb". Also enable the "mariadb server" below the "mysql support" option.
3. Run the build.sh and save_config.sh scripts to build and save the newly made changes to the menuconfig.

- [Original Source](https://mariadb.com/kb/en/library/cross-compiling-mariadb/)

# Blockers

There were issues with CMAKE_CXX_COMPILER after modifying the menuconfig according to the above steps. Please, see the attached image for the same. 

![BBB_Buildroot_MySQL_Issue](https://github.com/cu-ecen-5013/final-project-assignment-sast7580/blob/master/Issues_buildroot_BBB/MySQL_issue.PNG)


