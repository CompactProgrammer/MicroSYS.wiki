This is a list of all the commands that a device driver has.

`Word    Command`  
`0x0000  Initialize (only called when the driver is loaded)`  
`0x0001  Check for media (drive only)`  
`0x0002  Seek (if supported)`  
`0x0003  Build FSINFO block (drive only)`  
`0x0004  Input/read`  
`0x0005  No-wait input (character only)`  
`0x0006  Get input status`  
`0x0007  Flush input buffer (character only)`  
`0x0008  Control input (if supported)`  
`0x0009  Output/write`  
`0x000a  Output/write with verify (if supported)`  
`0x000b  Get output status`  
`0x000c  Flush output buffer (character only)`  
`0x000d  Control output (if supported)`  
`0x000e  Opened file (drive only)`  
`0x000f  Closed file (drive only)`  

## 0x0000: Initialize
Initializes the device(s). Error code is `0x09` on failure.
## 0x0001: Check For Media
Checks if there's any media in the drive. Error code is `0x03` if no media was found. Below is the parameter table:  
`Offset Size Contents`  
`0x0000 1    0 = no media, 1 = media found, 2 = media changed since last check`  
## 0x0002: Seek
Sets the byte or sector to read and write at.
## 0x0003: Build FSINFO Block
Returns information about the filesystem of a drive. See [FSINFO block](https://github.com/CompactProgrammer/MicroSYS/wiki/FSINFO-Block) for the structure. Error code is `0x08` on failure.
## 0x0004: Input/Read
Returns data from the device. Character devices should receive one byte, and drive devices should receive multiple bytes, depending on the size of a sector and how many sectors to read. If the driver controls a drive device, below is how the parameter section should be:  
`Offset Size Contents`  
`0x0000 2    Sectors to read`  
`0x0002 2    Starting sector`  
`0x0004 2    Segment of buffer`  
`0x0006 2    Offset of buffer`  
`0x0008 1    Drive device select`  
## 0x0005: No-Wait Input
Returns data from the device without waiting. If there's no data to return, an error is returned.
## 0x0006: Get Input Status
Checks if the device is ready to receive data. If not, error `0x05` is returned.
## 0x0007: Flush Input Buffer
Empties the input buffer.
## 0x0008: Control Input
Sends a driver specific command, like setting the baud rate for a serial port.
## 0x0009: Output/Write
Sends data to the device. Character devices should return one byte, and drive devices should return multiple bytes, depending on the size of a sector and how many sectors to read. If the driver controls a drive device, below is how the parameter section should be:  
`Offset Size Contents`  
`0x0000 2    Sectors to write`  
`0x0002 2    Starting sector`  
`0x0004 2    Segment of buffer`  
`0x0006 2    Offset of buffer`  
`0x0008 1    Drive device select`  
## 0x000a: Output/Write With Verify
Sends data to the device and verifies it.
## 0x000b: Get Output Status
Checks if the device is ready to send data. If not, error `0x06` is returned.
## 0x000c: Flush Output Buffer
Empties the output buffer.
## 0x000d: Control Output
Returns the output of a driver specific command, like sending the echo byte of a keyboard.
## 0x000e: Opened File
Tells the driver that a file on a drive device the driver controls was opened. Below is the parameter section:  
`Offset Size Contents`  
`0x0000 1    Drive device select`  
`0x0001 2    Length of filename`  
`0x0003 ...  Filename`  
## 0x000e: Closed File
Tells the driver that a file on a drive device the driver controls was closed. Below is the parameter section:  
`Offset Size Contents`  
`0x0000 1    Drive device select`  
`0x0001 2    Length of filename`  
`0x0003 ...  Filename`  