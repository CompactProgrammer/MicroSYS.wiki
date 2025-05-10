This is a list of functions built in to the system.

There are two ways to call system functions. The first is to make a call header and call INT 0x20, and the other is to put the function in AX, put a pointer to the parameters in ES:SI, and call INT 0x21. Both ways return the same data.

## API Call Header
`Start Size Contents`  
`0x00  1    Length of header (16)`  
`0x01  1    Length of parameter section (0 if no parameters)`  
`0x02  8    API ID (all nulls defaults to this API, or use 'MICROSYS')`  
`0x0a  2    API function`  
`0x0c  4    Reserved`  
`0x10  ...  Parameters (varies by function)`

## 0x00: Terminate  
### Parameters  
`Offset Size Contents`  
`0x00   2    Exit code`  
### Returns
None
### Info
Terminates the program.
## 0x01: Get/Set Default Disk  
### Parameters
`Offset Size Contents`  
`0x00   1    0 to get, 1 to set`  
`0x01   1    Drive of default disk (if setting)`
### Returns
`Offset Size Contents`  
`0x00   1    Drive of default disk (if getting)`
### Info
Gets or sets the default disk that MicroSYS uses in file operations.
## 0x02: Set INT Vector  
### Parameters
`Offset Size Contents`  
`0x00   1    Interrupt vector to set`  
`0x01   2    Segment of handler`  
`0x03   2    Offset of handler`  
### Returns
None
### Info
Sets an interrupt vector to a different handler.
## 0x03: Get/Set Date  
### Parameters
`Offset Size Contents`  
`0x00   1    0 to get, 1 to set`  
`0x01   2    Year (if setting, ex: 0x2025)`  
`0x03   1    Month (if setting, ex: 0x05)`  
`0x04   1    Day (if setting, ex: 0x06)`  
### Returns
`Offset Size Contents`  
`0x00   2    Year (if getting)`  
`0x02   1    Month (if getting)`  
`0x03   1    Day (if getting)`  
### Info
Gets or sets the current date stored in the real-time clock. Uses BCD in 24-hour time (ex: 0x1324 = 1:24PM).
## 0x04: Get/Set Time  
### Parameters
`Offset Size Contents`  
`0x00   1    0 to get, 1 to set`  
`0x01   1    Hour (if setting, ex: 0x22)`  
`0x02   1    Minute (if setting, ex: 0x45)`  
`0x03   1    Second (if setting, ex: 0x50)`  
### Returns
`Offset Size Contents`  
`0x00   1    Hour (if getting)`  
`0x01   1    Minute (if getting)`  
`0x02   1    Second (if getting)`  
### Info
Gets or sets the current time stored in the real-time clock. Uses BCD in 24-hour time.
## 0x05: Get MicroSYS Version  
### Parameters
None
### Returns
`Offset Size Contents`  
`0x00   1    Major version number`  
`0x01   1    Minor version number`  
`0x02   2    Build ID`  
### Info
Returns the version of MicroSYS in BCD format (ex: 0x0110 = 1.10)
## 0x06: Terminate Stay Resident  
### Parameters
`Offset Size Contents`  
`0x00   2    Exit code`  
`0x02   2    Segment of code section to keep resident`  
`0x04   2    Size of section to keep resident`  
`0x06   2    Size of new data segment`
### Returns
`Offset Size Contents`  
`0x00   2    Relocatable code segment of TSR`  
`0x02   2    Relocatable data segment of TSR`
### Info
Terminates the program, but keeps a section of the program around. Can be used for things like interrupts, non-MicroAPI drivers, and more.
## 0x07: Get Drive Information  
### Parameters
None
### Returns
`Offset Size Contents`  
`0x00   1    Drive type`  
`0x01   1    INT 0x13 drive number`  
`0x02   2    Size of drive in KB`  
### Info
Returns information about the current drive.
## 0x08: Get Boot Drive  
### Parameters
None
### Returns
`Offset Size Contents`  
`0x00   1    Boot drive`
### Info
Returns what drive MicroSYS started up from.
## 0x09: Get Drive Free Space  
### Parameters
None
### Returns
`Offset Size Contents`  
`0x00   2    Free space of drive in KB`
### Info
Returns the amount of free space in a drive.
## 0x0a: Load Program  
### Parameters
`Offset Size Contents`  
`0x00   ...  Filename of program`
### Returns
None
### Info
Loads a program into memory. The length of the parameter section is the length of the filename.
## 0x0b: Execute Loaded Program  
### Parameters
None
### Returns
None
### Info
Jumps to the loaded program.
## 0x0c: Allocate Memory  
### Parameters
`Offset Size Contents`  
`0x00   2    Memory to allocate in KB`  
### Returns
`Offset Size Contents`  
`0x00   2    Memory allocated in KB`  
`0x02   2    Allocation ID`
### Info
Allocates memory.
## 0x0d: Free Memory  
### Parameters
`Offset Size Contents`  
`0x00   2    Allocation ID`
### Returns
None
### Info
Frees a chunk of allocated memory.
## 0x0e: Resize Memory Allocation  
### Parameters
`Offset Size Contents`  
`0x00   2    Allocation ID`  
`0x02   2    Size to set to in KB`
### Returns
None
### Info
Changes the size of a memory allocation.
## 0x0f: Get Exit Code  
### Parameters
None
### Returns
`Offset Size Contents`  
`0x00   2    Exit code`
### Info
Returns the exit code of the terminated program.
## 0x10: Get/Set Current Directory
### Parameters
`Offset Size Contents`  
`0x00   1    0 to get, 1 to set`  
`0x01   ...  New current directory`  
### Returns
`Offset Size Contents`  
`0x00   ...  Current directory`
### Info
Gets or sets the current directory.
## 0x11: Create File  
### Parameters
`Offset Size Contents`  
`0x00   1    Attributes`  
`0x01   ...  File name`  
### Returns
`Offset Size Contents`  
`0x00   ...  Full path of file`  
### Info
Creates a new file.
## 0x12: Open File  
### Parameters
`Offset Size Contents`  
`0x00   ...  File name`  
### Returns
`Offset Size Contents`  
`0x00   2    Handle ID`  
`0x02   ...  Full path of file`  
### Info
Opens a file for reading and editing.
## 0x13: Close File  
### Parameters
`Offset Size Contents`  
`0x00   2    Handle ID`  
### Returns
None
### Info
Closes an opened file.
## 0x14: Append Blocks to File  
### Parameters
`Offset Size Contents`  
`0x00   2    Handle ID`  
`0x02   2    Blocks to append`  
`0x04   2    Length of appended data`  
`0x06   2    Segment of data to append`  
`0x08   2    Offset of data to append`
### Returns
None
### Info
Appends a block to an opened file.
## 0x15: Read Blocks From File  
### Parameters
`Offset Size Contents`  
`0x00   2    Handle ID`  
`0x02   2    Blocks to read`  
`0x04   2    Starting block`  
`0x06   2    Segment to put data`  
`0x08   2    Offset to put data`
### Returns
None
### Info
Reads blocks from an opened file.
## 0x16: Write Blocks to File  
### Parameters
`Offset Size Contents`  
`0x00   2    Handle ID`  
`0x02   2    Blocks to write`  
`0x04   2    Starting block`  
`0x06   2    Segment of data`  
`0x08   2    Offset of data`
### Returns
None
### Info
Writes blocks to an opened file.
## 0x17: Delete Blocks From File  
### Parameters
`Offset Size Contents`  
`0x00   2    Handle ID`  
`0x02   2    Blocks to delete`  
### Returns
None
### Info
Deletes blocks from an opened file.
## 0x18: Delete File  
### Parameters
`Offset Size Contents`  
`0x00   ...  Filename`  
### Returns
None
### Info
Deletes a file.
## 0x19: Move File  
### Parameters
`Offset Size Contents`  
`0x00   1    Length of filename`  
`0x01   ...  Filename`  
`...    1    Length of destination directory`  
`...    ...  Destination directory`  
### Returns
`Offset Size Contents`  
`0x00   ...  Full path of file`
### Info
Moves a file to another location.
## 0x1a: Copy File  
### Parameters
`Offset Size Contents`  
`0x00   1    Length of source filename`  
`0x01   ...  Source filename`  
`...    1    Length of destination file path`  
`...    ...  Destination file path`  
### Returns
`Offset Size Contents`  
`0x00   ...  Full path of file`
### Info
Copies a file to another location.
## 0x1b: Get/Set File Attributes  
### Parameters
`Offset Size Contents`  
`0x00   1    0 to get, 1 to set`  
`0x01   1    New attributes (if setting)`  
`0x02   ...  Filename`
### Returns
`Offset Size Contents`  
`0x00   1    Attributes (if getting)`
### Info
Gets or sets the attributes of a file.
## 0x1c: Rename File  
### Parameters
`Offset Size Contents`  
`0x00   1    Length of name of file to rename`  
`0x01   ...  Name of file to rename`  
`...    1    Length of new filename`  
`...    ...  New filename`
### Returns
`Offset Size Contents`  
`0x00   ...  Full path of file`
### Info
Renames a file.
## 0x1d: Get File Date & Time  
### Parameters
`Offset Size Contents`  
`0x00   ...  Filename`
### Returns
`Offset Size Contents`  
`0x00   2    Year`  
`0x02   1    Month`  
`0x03   1    Day`  
`0x04   1    Hour`  
`0x05   1    Minute`  
`0x06   1    Second`  
### Info
Returns the date and time of a file.
## 0x1e: Get Filesystem Info  
### Parameters
None
### Returns
`Offset Size Contents`  
`0x00   1    Filesystem ID`  
`0x01   1    Sectors per block/cluster`  
`0x02   2    Bytes per sector`  
`0x04   2    Sectors in volume`  
`0x06   2    Reserved`  
`0x08   8    File system name`  
### Info
Returns information about the filesystem.