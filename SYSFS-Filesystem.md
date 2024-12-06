### SYSFS Structure
`| Boot block | Root folder | Data area |`

# Boot Block
The boot block is two sectors containing the volume information and boot code.
## Volume Information
`Byte    Size    Contents`  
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
`0x14    8       Volume label`  