# About SYSFS
SYSFS is a filesystem inspired by the FAT filesystem.

# SYSFS Features
* Requires a small memory footprint
* Maximum file size of 2^48 - 1 bytes
* File names can be Unicode or ASCII

# SYSFS Structure
`| Boot block | Block entry table (BET) | Data area/root directory |`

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
`0x00a  1    Blocks per directory`  
`0x00b  1    Sectors per BET`  
`0x00c  2    Sectors per track`  
`0x00e  2    Number of heads`  
`0x010  4    Sectors before filesystem`  
`0x014  1    INT 0x13 drive number`  
`0x015  1    Drive type`  
`0x016  4    Volume serial number`  
`0x01a  2    First BET entry of root directory`  
`0x01c  1    Bytes per BET entry`  
`0x01d  3    Reserved`  
`0x020  32   16-character Unicode volume label`  
`0x040  446  Boot block`  
`0x1fe  2    Boot signature`  
`0x200  ...  Rest of boot block`
### Drive Types
`Byte Type`  
`0xcd CD drive`  
`0xd0 Hard drive (CHS)`  
`0xd1 Hard drive (LBA)`  
`0xf2 1.2M floppy drive`  
`0xf4 1.44M floppy drive`  
`0xf7 720K floppy drive`  
# Block Entry Table (BET)
The BET is a table of 4-byte entries describing each block in a volume.
## Entry
`Start Size Contents`  
`0x00  1    Block descriptor`  
`0x01  1    Checksum of block`  
`0x06  2    Next block in allocation`
## Block Descriptors
`Byte  Meaning`  
`0x00  Block not allocated`  
`0xfc  Root directory block`  
`0xfd  Reserved block`  
`0xfe  Bad block`  
`0xff  Last block in file`  
`Other Block allocated`  
# Data Area
The data area contains the contents of all files and directories.
## Directories
The root directory can be anywhere in the data area. The size of directories are in the volume information. The location of the root directory is there too.
### File & Directory Entry
`Start Size Contents`  
`0x00  22   11-character Unicode or 22-character ASCII filename`  
`0x16  4    File extension (ALWAYS ASCII)`  
`0x1a  1    Flags`  
`0x1b  2    Creation time`  
`0x1d  2    Creation date`  
`0x1f  2    Modify time`  
`0x21  2    Modify date`  
`0x23  1    Creation year`  
`0x24  1    Modify year`  
`0x25  2    Low word of file size (0-15)`  
`0x27  2    First BET entry of file`  
`0x29  2    Middle word of file size (16-31)`  
`0x2b  1    Size of entry`  
`0x2c  2    High word of file size (32-47)`  
`0x2e  2    Reserved`  
### Entry Flags
`Bit Flag`  
`0     Read-only`  
`1     Hidden`  
`2     System`  
`3     Backed up`  
`4     Directory`  
`5     Unicode filename (ASCII if 0)`  
`6     Reserved`  
`7     Ignore entry`