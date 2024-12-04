A device driver begins with this structure and this data stays in memory after installation.

`Offset Size Contents`  
`0      1    Device Type`  
`1      2    Pointer to main code`  
`3      2    Relocatable segment`  
`5      3    Reserved`  
`8      8    Device name`