CONFIG.SYS is the file that contains the configuration settings of MicroSYS.

When MicroSYS starts up, it looks in the MICROSYS directory for this file.

## Commands
`Command          Function`  
`STACK <size>     Sets the size of the stack`  
`MAXFILES <files> Sets the maximum allowed opened files`  
`DRIVER <path>    Installs a driver`  
`SHELL <path>     Sets the program to use as the shell`  

## Example
`MAXFILES 10`  
`STACK 2048`  
`SHELL DIR\SHELL.APP`  
`DRIVER 00]DRIVER1.SYS`  
`DRIVER 00]STUFF\DRIVER2.SYS`  