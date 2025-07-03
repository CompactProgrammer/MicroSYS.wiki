## Device Driver Header
The device driver header starts at the beginning of the file.  
`Offset Size Contents`  
`0x00   1    Signature (0xde)`  
`0x01   1    Length of driver header`  
`0x02   1    Driver flags`   
`0x03   1    Number of drives supported (drive devices, set to 0x00 for character devices)`  
`0x04   2    Offset of load routine`  
`0x06   2    Offset of execute routine`  
`0x08   2    Relocatable segment of driver (MicroSYS sets this, code and data in same segment)`  
`0x0a   2    Memory required by driver in 16-byte paragraphs (0x1234 = 0x12340)`  
`0x0c   8    Driver ID (ASCII string padded with spaces used by character devices, set to all spaces for drive devices)`
### Driver Flags
`Bit  Flag`  
`0    Removable media (only applies to drive devices)`  
`1    Supports verify`  
`2    Supports seek`  
`3-6  Reserved`  
`7    Built into kernel (only drivers built into the kernel should have this set)`  
## To Make a Driver
* Create a file with the .SYS extension
* Add the driver signature and fill out the driver header
* Make the load and execute routines
## Naming a Driver
There is only one rule that names of drivers have to follow: the first character of the driver ID cannot be a space. There are two reasons for this. The first is because drive devices are detected by seeing if there's a space at the start of the ID, and the second is because the ID of character devices cannot have empty strings.