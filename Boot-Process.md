### 1) The boot sector is read and executed by the BIOS.
The boot sector loads the boot block. The boot block contains code to look at the first entry in the root folder. The first entry should be a file called BOOTLDR.BIN. It contains the first part of the code that starts MicroSYS. Once found, it is loaded into memory and control is passed to it. If the first entry isn't BOOTLDR.BIN, an error will appear on screen and the computer will reboot when you press a key.
### 2) BOOTLDR.BIN gets control.
BOOTLDR.BIN displays the 'Starting MicroSYS...' message. Then it looks for a file called [CONFIG.SYS](https://github.com/CompactProgrammer/MicroSYS/wiki/CONFIG.SYS/_edit) in the root folder. Once found, it is read and processed as a series of configuration commands. If the command 'BOOTPARAMS' doesn't contain 'NODELAY', there will be a delay of a couple seconds before executing the rest of CONFIG.SYS.
### 3) The kernel is loaded.
After CONFIG.SYS is processed, the bootloader will search \MICROSYS for the core kernel (KNLCORE.BIN). Once found, it is loaded and control is passed to it.
### 4) The kernel gets control.
The kernel will modify the IDT, load modules, get info on the computer, and anything else to set up. Then control is passed to the shell.
### 5) The shell gets control.
COMMAND.APP displays the command prompt and you can start using MicroSYS.