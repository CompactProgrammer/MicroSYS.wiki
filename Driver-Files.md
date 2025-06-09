## Device Driver Header
The device driver header starts at the beginning of the file.  
`Offset Size Contents`  
`0x00   2    Signature (0xd146)`  
`0x02   2    Segment of next header (set by MicroSYS)`  
`0x04   2    Offset of next header (set by MicroSYS)`  
`0x06   1    Driver flags`   
`0x07   1    Number of drives supported (for drive devices, set to 0x00 for character devices)`  
`0x08   2    Offset of load routine`  
`0x0a   2    Offset of execute routine`  
`0x0c   2    Memory required (in 16-byte paragraphs, 0x1800 = 0x18000)`  
`0x10   8    Driver ID (8-character ASCII string used by character devices, set to all spaces for drive devices)`  
`0x18   8    Reserved`
### Driver Flags
`Bit  Flag`  
`0    Supports control I/O`  
`1    Removable media (only applies to drive devices)`  
`2    Supports reading`  
`3    Supports writing`  
`4-7 Reserved`  
## To Make a Driver
* Create a file with the .SYS extension
* Add the driver signature and fill out the driver header
* Make the load and execute routines