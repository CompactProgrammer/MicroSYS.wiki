1. BIOS passes control to the boot disk (BOOT.SYS file).
2. BOOT.SYS initializes some devices that don't use a driver.
3. BOOT.SYS then searches for the MicroSYS kernel and executes it.
4. The kernel does some miscellaneous operations to set itself up.
5. The kernel then installs any system drivers in the \MICROSYS\DRIVERS\ directory.
6. The kernel then performs commands in the BOOTCFG.SYS file.
7. The kernel then searches for the shell and executes it.
8. The shell sets up its environment and performs commands in the AUTOEXEC.CMD file.
9. The shell then displays its menu and MicroSYS has finished booting.