## Device Driver Header
The device driver header starts at the beginning of the file.  
`Offset Size Contents`  
`0x00   2    Signature (0xd146)`  
`0x02   2    Segment of next header (set by MicroSYS)`  
`0x04   1    Driver flags`   
`0x05   1    Number of drives supported (drive devices, set to 0x00 for character devices)`  
`0x06   2    Offset of load routine`  
`0x08   2    Offset of execute routine`  
`0x0a   2    Relocatable segment (set by MicroSYS, code and data in same segment)`  
`0x0c   4    Reserved`  
`0x10   8    Driver ID (ASCII string padded with spaces used by character devices, set to all spaces for drive devices)`
### Driver Flags
`Bit  Flag`  
`0    Supports control I/O`  
`1    Removable media (only applies to drive devices)`  
`2    Supports reading`  
`3    Supports writing`  
`4    Supports verify`  
`5-7  Reserved`  
## To Make a Driver
* Create a file with the .SYS extension
* Add the driver signature and fill out the driver header
* Make the load and execute routines