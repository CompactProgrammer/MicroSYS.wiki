This is a list of all the commands that a device driver has.

`Word    Command`  
`0x0000  Initialize (only called when the driver is installed)`  
`0x0001  Check for media (drive only)`  
`0x0002  Seek (if supported)`  
`0x0003  Build FSINFO block (drive only)`  
`0x0004  Input/read`  
`0x0005  No-wait input (character only)`  
`0x0006  Get input status`  
`0x0007  Flush input buffer (character only)`  
`0x0008  Output/write`  
`0x0009  Output/write with verify (if supported)`  
`0x000a  Get output status`  
`0x000b  Flush output buffer (character only)`  
`0x000c  Detect media change (drive only)`  
`0x000d  Opened file (drive only)`  
`0x000e  Closed file (drive only)`  
`0x000f  Check for open files (drive only)`  
`0xff..  Driver specific commands (up to 256 driver specific commands)`  

## 0x0000: Initialize
Initializes the device(s). Error code is `0x09` on failure.
## 0x0001: Check For Media
Checks if there's any media in the drive. Error code is `0x03` if no media was found.
## 0x0002: Seek
Sets the byte or sector to read and write at. Below is how the parameter section should be:  
`Offset Size Contents`  
`0x0000 2    Byte/sector to seek`  
## 0x0003: Build FSINFO Block
Returns information about the filesystem of a drive. See [FSINFO block](https://github.com/CompactProgrammer/MicroSYS/wiki/FSINFO-Block) for the structure. Error code is `0x08` on failure.
## 0x0004: Input/Read
Returns data from the device. If the driver controls a character device, below is how the returned data section should be:  
`Offset Size Contents`  
`0x0000 ...  Data transferred (size of data is the length of the returned data section)`  
If the driver controls a drive device, below is how the parameter section should be:  
`Offset Size Contents`  
`0x0000 2    Sectors to read`  
`0x0002 2    Segment of buffer`  
`0x0004 2    Offset of buffer`  
`0x0006 1    Drive device select`  
## 0x0005: No-Wait Input
Returns data from the device without waiting. If there's no data to return, error `0x05` is returned.
## 0x0006: Get Input Status
Checks if the device is ready to send data. If not, error `0x05` is returned.
## 0x0007: Flush Input Buffer
Empties the input buffer.
## 0x0008: Output/Write
Sends data to the device. If the driver controls a character device, below is how the parameter section should be:  
`Offset Size Contents`  
`0x0000 ...  Data to transfer (size of data is the length of the parameter section)`  
If it controls a drive device, below is how the parameter section should be:  
`Offset Size Contents`  
`0x0000 2    Sectors to write`  
`0x0002 2    Segment of buffer`  
`0x0004 2    Offset of buffer`  
`0x0006 1    Drive device select`  
## 0x0009: Output/Write With Verify
Sends data to the device and verifies it. The parameter section should be the same as the output/write operation.
## 0x000a: Get Output Status
Checks if the device is ready to receive data. If not, error `0x06` is returned.
## 0x000b: Flush Output Buffer
Empties the output buffer.
## 0x000c: Detect Media Change
Detects if the media in a removable drive has been changed. Below is the returned data:  
`Offset Size Contents`  
`0x0000 1    0 = Media not changed, 1 = media changed`  
## 0x000d: Opened File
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
## 0x000f: Check For Open Files
Returns the number of files that are opened on a drive. Below is the returned data:  
`Offset Size Contents`  
`0x0000 1    Files opened`  