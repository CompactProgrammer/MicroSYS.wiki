### 1) The boot sector is read and executed by the BIOS.
The boot sector loads the boot block. The boot block contains code to look at the first entry in the root folder. The first entry should be a file called BOOTLDR.BIN. It contains the first part of the code that starts MicroSYS. Once found, it is loaded into memory and control is passed to it. If the first entry isn't BOOTLDR.BIN, an error will appear on screen and the computer will reboot when you press a key.
### 2) BOOTLDR.BIN gets control.
BOOTLDR.BIN displays the 'Starting MicroSYS...' message. Then it looks for a file called [CONFIG.SYS](https://github.com/CompactProgrammer/MicroSYS/wiki/CONFIG.SYS/_edit) in the root folder. Once found, it is read and processed as a series of configuration commands. If the command 'BOOTPARAMS' doesn't contain 'NODELAY', there will be a delay of a couple seconds before executing the rest of CONFIG.SYS.
### 3) CONFIG.SYS finishes executing.
If the command 'SHELL' appears in CONFIG.SYS, the APP file specified by it will be used as the MicroSYS shell. If not, 'COMMAND.APP' will be used. BOOTLDR.BIN will look for the APP file in the root folder, and if not found, it will search \MICROSYS. Once found, control will be passed to it.
### 4) COMMAND.APP gets control.
COMMAND.APP displays the command prompt and you can start using MicroSYS.