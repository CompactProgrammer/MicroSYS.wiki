This is a list of all the commands that a device driver has.

`Word    Command`  
`0x0000  Initialize (only called when the driver is loaded)`  
`0x0001  Check for media (drive only)`  
`0x0002  Build FSINFO block (drive only)`  
`0x0003  Input/read`  
`0x0004  No-wait input (character only)`  
`0x0005  Get input status (character only)`  
`0x0006  Flush input buffer (character only)`  
`0x0007  Control input (if supported)`  
`0x0008  Output/write`  
`0x0009  Output/write with verify (if supported)`  
`0x000a  Get output status (character only)`  
`0x000b  Flush output buffer (character only)`  
`0x000c  Control output (if supported)`  
`0x000d  Opened file (drive only)`  
`0x000e  Closed file (drive only)`  