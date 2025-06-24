This is a list of all the commands that a device driver has.

`Word    Command`  
`0x0000  Initialize (only called when the driver is loaded)`  
`0x0001  Check for media (drive only)`  
`0x0002  Reserved`  
`0x0003  Build FSINFO block (drive only)`  
`0x0004  Input/read`  
`0x0005  No-wait input (character only)`  
`0x0006  Get input status (character only)`  
`0x0007  Flush input buffer (character only)`  
`0x0008  Control input (if supported)`  
`0x0009  Output/write`  
`0x000a  Output/write with verify (if supported)`  
`0x000b  Get output status (character only)`  
`0x000c  Flush output buffer (character only)`  
`0x000d  Control output (if supported)`  
`0x000e  Opened file (drive only)`  
`0x000f  Closed file (drive only)`  

## 0x0000: Initialize
### Expects
Nothing
### Returns
Nothing
### Info
Initializes the driver and is used only once

## 0x0001: Check For Media
### Expects
