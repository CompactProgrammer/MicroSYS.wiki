This is a list of functions built in to the system.

To call these functions, put the function number in AH, put the parameters in the registers, and call `INT 0x40`.

## 0x00: Terminate  
### Expects
`AH     0x00`  
`BX     Exit code`  
### Returns
`Nothing`  
### Info
`Terminates the current running program and returns to the parent program`  
## 0x01: Get Default Disk  
### Expects
`AH     0x01`  
### Returns
`AH     Default disk`  
### Info
`Returns the default disk used in file operations`  
## 0x02: Set Default Disk  
### Expects
`AH     0x00`  
`AL     Default disk`  
### Returns
`Nothing`  
### Info
`Sets the default disk used in file operations`  
## 0x02: Set INT Vector  
### Expects
`AH     0x00`  
`AL     INT vector`  
`BX     Handler segment`  
`CX     Handler offset`  
### Returns
`Nothing`  
### Info
`Sets the handler for an interrupt vector`  
## 0x03: Get MicroSYS Version  
### Expects
`AH     0x00`  
### Returns
`AH     Major number`  
`AL     Minor number`  
### Info
`Returns the MicroSYS version`  
## 0x04: Terminate Stay Resident  
### Expects
`AH     0x00`  
`BX     Exit code`  
`CX     Memory to keep resident (in 16-byte paragraphs, 0x1800 = 0x18000)`  
### Returns
`Nothing`  
### Info
`Terminates the current running program but keeps some memory resident`  
## 0x05: Get Drive Information  
### Expects
`AH     0x00`  
`AL     Drive number`  
### Returns
`AX     Number of clusters in drive`  
`BH     Sectors per cluster`  
`CX     Bytes per sector`  
`DX     Sectors preceding drive`  
### Info
`Returns information about the drive`  
## 0x06: Get Boot Drive  
### Expects
`AH     0x00`  
### Returns
`AL     Boot drive`  
### Info
`Returns the drive that MicroSYS started up from`  
## 0x07: Get Drive Free Clusters  
### Expects
`AH     0x00`  
`AL     Drive`  
### Returns
`AX     Free clusters`  
### Info
`Returns the number of free clusters in a drive`  
## 0x08: Load and Execute Program  
### Expects
`AH     0x00`  
`ES:SI  Filename`  
### Returns
`Nothing`  
### Info
`Terminates the current running program and returns to the parent program`  
## 0x09: Allocate Memory  
## 0x0a: Free Memory  
## 0x0b: Resize Memory Allocation  
## 0x0c: Get Exit Code  
## 0x1d: Get Current Directory  
## 0x1e: Set Current Directory  
## 0x1e: Create File  
## 0x1f: Open File  
## 0x10: Close File  
## 0x11: Read Blocks From File  
## 0x12: Write Blocks to File  
## 0x13: Delete File  
## 0x14: Move File  
## 0x15: Copy File  
## 0x16: Get File Attributes  
## 0x17: Set File Attributes  
## 0x17: Rename File  
## 0x18: Get File Information  