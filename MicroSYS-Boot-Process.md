1. BIOS passes control to the boot disk.
2. The first sector loads the boot block and then loads and executes the SYSBOOT.SYS file.
3. SYSBOOT initializes some devices that don't use a driver.
4. SYSBOOT loads the [CONFIG.SYS](https://github.com/CompactProgrammer/MicroSYS/wiki/CONFIG.SYS) file and processes it.
5. SYSBOOT then searches for the MicroSYS kernel and executes it.
6. The kernel does some miscellaneous operations to set itself up.
7. The kernel then installs any system drivers in the \MICROSYS\DRIVERS\ directory.
8. The kernel then searches for any device drivers specified in CONFIG.SYS and installs them.
9. The kernel then processes any other commands in CONFIG.SYS.
10. The kernel then searches for the shell specified in CONFIG.SYS and executes it.
11. The shell (assuming the user is using the MicroSYS shell) sets up its environment and executes any AUTOEXEC programs specified in CONFIG.SYS.
12. The shell displays its menu and MicroSYS has finished booting.