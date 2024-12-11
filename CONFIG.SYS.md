When MicroSYS starts up, it looks for a file name CONFIG.SYS. If the file exists, it is read and processed as a list of configuration commands.

`Command   Function`  
`DEVICE=   Install device driver`  
`API=      Install API`   
`COUNTRY=  Country information`  
`AUTOEXEC= Execute program after processing`  
`SHELL=    Shell to execute (must be an EXE file)`  
`BOOTOPTS= Boot options`  
`REM       Comment`  
`cmd?=     Put a question mark after a command to prompt the user whether to execute it or not`

## BOOTOPTS
There are multiple boot options that can affect the MicroSYS boot process.

`/B  Disable bootloader verifying`  
`/D  Disable 2 second delay before booting`  
`/I  Install/reinstall MicroSYS on next boot`  
`/L  Enable debug logging through COM1`  
`/R  Disable automatic restart on failure`