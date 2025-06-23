This is a list of functions built in to the system.

To call these functions, put the function number in AH, put the parameters in the registers, and call `INT 0x40`.

## 0x00: Terminate/Return to Parent Program  
### Expects
`AH     0x00`  
`AL     Subfunction`  
`BX     Exit code`  
### Returns
`Nothing`  
### Info
`Terminates the current running program and returns to the parent program. Below are the valid values of AL:`  
`AL   Subfunction`  
`0x00 Terminate`  
`0x01 Return to parent program`  
## 0x01: Get Default Disk  
### Expects
`AH     0x01`  
### Returns
`AH     Default disk`  
### Info
`Returns the default disk used in file operations`  
## 0x02: Set Default Disk  
### Expects
`AH     0x02`  
`AL     Default disk`  
### Returns
`Nothing`  
### Info
`Sets the default disk used in file operations`  
## 0x03: Set INT Vector  
### Expects
`AH     0x03`  
`AL     INT vector`  
`BX     Handler segment`  
`CX     Handler offset`  
### Returns
`Nothing`  
### Info
`Sets the handler for an interrupt vector`  
## 0x04: Get MicroSYS Version  
### Expects
`AH     0x04`  
### Returns
`AH     Major number`  
`AL     Minor number`  
### Info
`Returns the MicroSYS version (in ASCII)`  
## 0x05: Terminate Stay Resident  
### Expects
`AH     0x05`  
`BX     Exit code`  
`CX     Memory to keep resident (in 16-byte paragraphs, 0x1800 = 0x18000)`  
### Returns
`Nothing`  
### Info
`Terminates the current running program but keeps some memory resident`  
## 0x06: Get Drive Information  
### Expects
`AH     0x06`  
`AL     Drive number`  
### Returns
`AX     Number of clusters in drive`  
`BH     Sectors per cluster`  
`CX     Bytes per sector`  
`DX     Sectors preceding drive`  
### Info
`Returns information about the drive`  
## 0x07: Get Boot Drive  
### Expects
`AH     0x07`  
### Returns
`AL     Boot drive`  
### Info
`Returns the drive that MicroSYS started up from`  
## 0x08: Get Drive Free Clusters  
### Expects
`AH     0x08`  
`AL     Drive`  
### Returns
`AX     Free clusters`  
### Info
`Returns the number of free clusters in a drive`  
## 0x09: Load and Execute Program  
### Expects
`AH     0x09`  
`ES:SI  Pointer to filename`  
### Returns
`Nothing`  
### Info
`Loads and executes a program`  
## 0x0a: Allocate Memory  
### Expects
`AH     0x0a`  
`AL     Subfunction`  
`BX     Starting segment of allocation (if AL = 0x00)`  
`CX     Size of allocation (in 16-byte paragraphs)`  
### Returns
`Nothing`  
### Info
`Allocates memory. Below are valid values of AL:`  
`AL   Subfunction`  
`0x00 Allocate a specific location`  
`0x01 Allocate first location with enough space`  
## 0x0b: Free Memory  
### Expects
`AH     0x0b`  
`BX     Starting segment of allocation`  
### Returns
`Nothing`  
### Info
`Frees a memory allocation`  
## 0x0c: Resize Memory Allocation  
### Expects
`AH     0x0c`  
`BX     Starting segment of allocation`  
`CX     Size of allocation (in 16-byte paragraphs)`  
### Returns
`Nothing`  
### Info
`Resizes a memory allocation`  
## 0x0d: Get Exit Code  
### Expects
`AH     0x0d`  
### Returns
`AX     Exit code`  
### Info
`Returns the exit code of the most recent terminated program`  
## 0x0e: Get Current Directory  
### Expects
`AH     0x0e`  
`ES:SI  Pointer to buffer`  
### Returns
`ES:SI  Pointer to current directory path`  
### Info
`Returns the current directory`  
## 0x0f: Set Current Directory  
### Expects
`AH     0x0f`  
`ES:SI  Pointer to new directory path`  
### Returns
`Nothing`  
### Info
`Sets the current directory`  
## 0x10: Create File  
### Expects
`AH     0x10`  
`AL     File attributes`  
`ES:SI  Pointer to filename`  
### Returns
`Nothing`  
### Info
`Creates a new file`  
## 0x11: Open File  
### Expects
`AH     0x11`  
`ES:SI  Pointer to filename`  
### Returns
`AX     Opened file ID`  
### Info
`Opens a file`  
## 0x12: Close File  
### Expects
`AH     0x12`  
`BX     Opened file ID`  
### Returns
`Nothing`  
### Info
`Closes a file`  
## 0x13: Get File Pointer  
### Expects
`AH     0x13`  
`BX     Opened file ID`  
### Returns
`AX     File pointer`  
### Info
`Gets the file pointer of a file`  
## 0x14: Set File Pointer  
### Expects
`AH     0x14`  
`AL     Subfunction`  
`BX     Opened file ID`  
`CX     New file pointer`  
### Returns
Nothing
### Info
`Sets the file pointer of a file. Subfunctions:`  
`AL     Subfunction`  
`0x00   Set pointer to start of file + CX`  
`0x01   Set pointer to current location + CX`  
`0x02   Set pointer to current location - CX`  
`0x03   Set pointer to end of file - CX`  
## 0x15: Read From File  
### Expects
`AH     0x15`  
`BX     Opened file ID`  
`CX     Bytes to read`  
`ES:SI  Pointer to buffer`  
### Returns
`ES:SI  Pointer to data`  
### Info
`Reads bytes from a file`  
## 0x16: Write to File  
### Expects
`AH     0x16`  
`BX     Opened file ID`  
`CX     Bytes to write`  
`ES:SI  Pointer to buffer`  
### Returns
`Nothing`  
### Info
`Writes bytes to a file`  
## 0x17: Delete File  
### Expects
`AH     0x17`  
`ES:SI  Pointer to filename`  
### Returns
`Nothing`  
### Info
`Deletes a file`  
## 0x18: Move File  
### Expects
`AH     0x18`  
`ES:SI  Pointer to filename`  
`DS:DI  Pointer to directory path to move file to`  
### Returns
`Nothing`  
### Info
`Moves a file from one location to another`  
## 0x19: Copy File  
### Expects
`AH     0x19`  
`ES:SI  Pointer to filename`  
`DS:DI  Pointer to directory path to copy file to`  
### Returns
`Nothing`  
### Info
`Copies a file from one location to another`  
## 0x1a: Get File Attributes  
### Expects
`AH     0x1a`  
`ES:SI  Pointer to filename`  
### Returns
`AL     Attributes`  
### Info
`Returns the attributes of a file`  
## 0x1b: Set File Attributes  
### Expects
`AH     0x1b`  
`AL     New attributes`  
`ES:SI  Pointer to filename`  
### Returns
### Info
`Sets the attributes of a file`  
## 0x1c: Rename File  
### Expects
`AH     0x1c`  
`ES:SI  Pointer to filename`  
`DS:DI  Pointer to new filename`  
### Returns
`Nothing`  
### Info
`Renames a file`  
## 0x1d: Get File Size  
### Expects
`AH     0x1d`  
`ES:SI  Pointer to filename`  
### Returns
`DX:AX  Size of file`  
### Info
`Returns the size of a file`  
## 0x1e: Get File Creation Time and Date
### Expects
`AH     0x1e`  
`ES:SI  Pointer to filename`  
### Returns
`AH     Hour`  
`AL     Minute`  
`BH     Second`  
`CH     Day`  
`CL     Month`  
`DH     Century`  
`DL     Year`  
### Info
`Returns the creation date and time of a file`  
## 0x1f: Get File Modification Time and Date
### Expects
`AH     0x1f`  
`ES:SI  Pointer to filename`  
### Returns
`AH     Hour`  
`AL     Minute`  
`BH     Second`  
`CH     Day`  
`CL     Month`  
`DH     Century`  
`DL     Year`  
### Info
`Returns the modification date and time of a file`  