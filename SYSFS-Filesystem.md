### SYSFS Structure
`| Boot block | Root folder | Data area |`

# Boot Block
The boot block is two sectors containing the volume information and boot code.
## Volume Information
`Start   Size    Contents`  
`0x00    3       JMP code`  
`0x03    2       SYSFS signature ('FS')`  
`0x05    2       Bytes per sector`  
`0x07    1       Sectors per block`  
`0x08    1       Disk type`  
`0x09    2       Sectors in volume`  
`0x0b    2       Sectors per track`  
`0x0d    2       Number of heads`  
`0x0f    1       Sectors in root folder`  
`0x10    4       Volume ID`  
`0x14    4       Reserved`  
`0x18    8       Volume label`  
**Disk Types**  
`Byte    Type`  
`0x80    Hard disk drive`  
`0xf2    1.2MB floppy`  
`0xf4    1.44MB floppy`  
`0xf7    720K floppy`  
`0xf8    2.88MB floppy`
# Root Folder
The root folder contains the entries for files and folders in the root of the disk.
## Entry
`Start   Size    Contents`  
`0x00    11      Filename`  
`0x0b    3       File extension`  
`0x0e    1       Entry flags`  
`0x0f    1       Creation year`  
`0x10    4       Creation time/date`  
`0x14    2       Modification date`  
`0x16    1       Modification year`  
`0x17    1       Reserved`  
`0x18    2       First block of file`  
`0x1a    2       Last block of file`  
`0x1c    4       File size`  
### Entry Flags 
`Bit Flag`  
`0   Read-only`  
`1   Hidden`  
`2   System`  
`3   Backed up`  
`4   Subfolder`  
`5-7 Reserved`
## Filenames
The filename is an 11-byte string that is padded with spaces. SYSFS is not case-sensitive, so F.BIN and f.bin are the same file. There cannot be multiple files with the same name in a folder. The characters allowed in a filename are: A-Z, 0-9, spaces, apostrophe, '! # % & " () - @ ^ _ ~ {}'
# Data Area
This contains all the blocks of data in each file.