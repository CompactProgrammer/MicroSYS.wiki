When MicroSYS starts up, it looks for a UTF-16 file named CONFIG.SYS. If the file exists, it is read and processed as a list of configuration commands.

`Command   Function`  
`DEVICE=   Install device driver`  
`API=      Install API`   
`COUNTRY=  Country information`  
`AUTOEXEC= Execute programs after processing`  
`SHELL=    Shell to execute (must be an EXE file)`  
`BOOTOPTS= Boot options`  
`REM       Comment`  
`cmd?=     Put a question mark after a command to prompt the user whether to execute it or not`

## BOOTOPTS
There are multiple boot options that can affect the MicroSYS boot process. Each option is separated by a space.

`/D  Disable 2 second delay before booting`  
`/I  Install/reinstall MicroSYS on next boot`  
`/L  Enable debug logging through COM1`  
`/R  Disable automatic restart on failure`

## Example CONFIG.SYS
`SHELL=\MICROSYS\SHELL.EXE`  
`BOOTOPTS=/I /L /D`  
`DEVICE=\MICROSYS\KEYBOARD.DEV`  
`API?=\MICROSYS\OPTIONAL.API`  
`COUNTRY=USA`  
`AUTOEXEC=\MICROSYS\FIRST.EXE`  
`AUTOEXEC=\MICROSYS\SECOND.EXE`