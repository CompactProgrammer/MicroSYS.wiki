The FSINFO block is a structure designed to provide information about the filesystem on disk.

## Structure
`Offset Size Contents`  
`0x0000 2    Length of FSINFO block`  
`0x0002 1    Filesystem ID (0x96 means ISO9660)`  
`0x0003 2    Bytes per sector`  
`0x0005 1    Sectors per cluster/block`  
`0x0006 4    Sectors in filesystem`  
`0x000a 4    Sectors before filesystem`  
`0x000e 1    Reserved`  
`0x000f 1    Length of volume label`  
`0x0010 ...  Volume label`  
`...    1    Length of filesystem specific info`  
`...    ...  Filesystem specific info`  

## Filesystem Specific Info
This contains information that is specific to one filesystem.
### FAT
The length of the filesystem specific info for FAT is 15.  
`Offset Size Contents`  
`0x0000 1    FAT type (allowed values are 12, 16, 32, and 255, type 255 is exFAT)`  
`0x0001 2    Number of reserved sectors`  
`0x0003 1    Number of FATs`  
`0x0004 2    Number of root directory entries`  
`0x0006 1    Media descriptor`  
`0x0007 2    Sectors per FAT`  
`0x0009 4    Volume serial number`  
`0x000d 2    FAT32 version number`  
### ISO 9660
The length of the filesystem specific info for ISO 9660 is 20.  
`Offset Size Contents`  
`0x0000 2    Total disks in volume set`  
`0x0002 2    Number of disk in volume set`  
`0x0004 4    Sector of path table`  
`0x0008 4    Size of path table`  
`0x000c 4    Sector of root directory`  
`0x0010 4    Length of root directory`  