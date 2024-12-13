1. BIOS passes control to the boot disk.
2. The first sector loads the boot block and then loads and executes the 'SYSBOOT.SYS file.
3. SYSBOOT loads the [CONFIG.SYS](https://github.com/CompactProgrammer/MicroSYS/wiki/CONFIG.SYS) file and processes it.
4. SYSBOOT then searches for the MicroSYS kernel and executes it.
5. The kernel then installs any system drivers in the \MICROSYS\DRIVERS\ directory.
6. The kernel then searches for any device drivers specified in CONFIG.SYS and installs them.
7. The kernel then processes any other commands in CONFIG.SYS.
8. The kernel then searches for the shell specified in CONFIG.SYS and executes it.
9. The shell (at least the MicroSYS shell) sets up its environment and executes any AUTOEXEC commands specified in CONFIG.SYS.
10. The shell displays its menu and MicroSYS has finished booting.