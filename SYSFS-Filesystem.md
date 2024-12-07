# SYSFS Features
* Built-in support for Unicode long filenames
* Maximum file size of 2^64 - 1 bytes
* Filenames up to 1024 bytes in size

# SYSFS Structure
`| Boot block | Data contents table (DCT) | Data area |`

# Boot Block
The reserved block is the first few sectors of SYSFS. It contains the volume information and boot code. It must be at least one sector in size.
## Volume Information
`Start  Size Contents`  
`0x000  3    JMP code`  
`0x003  1    SYSFS signature (0x29)`  
`0x004  2    Bytes per sector`  
`0x006  1    Sectors per block`  
`0x007  1    Size of boot block in sectors`  
`0x008  2    Sectors in volume`  
`0x00a  1    Sectors per directory`  
`0x00b  1    Sectors per DCT`  
`0x00c  2    Sectors per track`  
`0x00e  2    Number of heads`  
`0x010  4    Sectors before filesystem`  
`0x014  1    INT 0x13 drive number`  
`0x015  1    Drive type`  
`0x016  4    Volume serial number`  
`0x01a  2    First DCT entry of root directory`  
`0x01c  4    Reserved`  
`0x020  32   Unicode volume label`  
`0x040  446  Boot block`  
`0x1fe  2    Boot signature`  
`0x200  ...  Rest of boot block`
### Drive Types
`Byte Type`  
`0x80 Hard drive`  
`0xe0 CD drive`  
`0xf2 1.2M floppy drive`  
`0xf4 1.44M floppy drive`  
`0xf7 720K floppy drive`  
# Data Contents Table (DCT)
The DCT is a table of 