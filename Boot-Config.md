When MicroSYS starts up, it looks for a file named BOOTCONFIG.SYS. If the file exists, it is read and processed as a list of configuration commands.

`Command   Function`  
`DRIVER=   Install specific driver`  
`API=      Install API`   
`COUNTRY=  Country information`  
`AUTOEXEC= Execute programs after processing`  
`SHELL=    Shell to execute (must be an EXE file)`  
`BOOTOPTS= Boot options`  
`REM       Comment`  
`cmd?=     Put a question mark after a command to prompt the user whether to execute it or not`

## BOOTOPTS
There are multiple boot options that change how MicroSYS operates. Each option is separated by a space.

`/I  Install/reinstall MicroSYS on next boot`  
`/L  Enable debug logging through COM1`  
`/R  Disable automatic restart on failure`

## Example BOOTCONFIG.SYS
`SHELL=MICROSYS\SHELL.EXE`  
`BOOTOPTS=/I /L`  
`DRIVER=MICROSYS\KEYBOARD.DEV`  
`API?=MICROSYS\OPTIONAL.API`  
`COUNTRY=USA`  
`AUTOEXEC=MICROSYS\AUTOEXEC.CMD`