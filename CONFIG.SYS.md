CONFIG.SYS is the file that contains the configuration settings of MicroSYS.

When MicroSYS starts up, it looks in the MICROSYS directory for this file.

## Structure
`Offset Size Contents`  
`0x0000 1    Country ID`  
`0x0001 1    Maximum allowed opened files`  
`0x0002 2    Size of stack`  
`0x0004 28   Reserved`  
`0x0020 2    Length of drivers to install`  
`0x0022 ...  Drivers to install`  

### Drivers To Install
This lists the paths of every driver to install on startup. Every file path is separated by a semicolon. Example: `00\DIR\DRIVER1.SYS;00\DRIVER2`