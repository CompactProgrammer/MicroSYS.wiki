1. BIOS passes control to the boot disk.
2. The first sector loads and executes the BOOT.SYS file.
3. BOOT.SYS initializes some devices that don't use a driver.
5. BOOT.SYS then searches for the MicroSYS kernel and executes it.
6. The kernel does some miscellaneous operations to set itself up.
7. The kernel then installs any system drivers in the \MICROSYS\DRIVERS\ directory.
10. The kernel then searches for the MicroSYS shell and executes it.
11. The shell sets up its environment and executes any programs in the \MICROSYS\AUTOEXEC\ directory.
12. The shell then displays its menu and MicroSYS has finished booting.