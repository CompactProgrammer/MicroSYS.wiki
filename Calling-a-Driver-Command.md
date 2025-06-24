To call a device driver function, you must:
1. Fill out the call header
2. Set `DS:SI` to a pointer to the call header
3. Call `INT 0x4f`
4. `DS:SI` will be a pointer to the return header

## Call Header
`Offset Size Contents`  
`0x0000 1    Length of header (not including parameter section)`  
`0x0001 2    Command`  
`0x0003 1    Drive number (drive devices, set to 0x00 for character devices)`  
`0x0004 8    Driver ID (character devices, set to all spaces for drive devices)`  
`0x000c 3    Reserved`  
`0x000f 1    Length of parameter section`  
`0x0010 ...  Parameter section`  

## Return Header
`Offset Size Contents`  
`0x0000 1    Length of header (not including returned data section)`  
`0x0001 2    Command`  
`0x0003 1    Drive number (drive devices, set to 0x00 for character devices)`  
`0x0004 8    Driver ID (character devices, set to all spaces for drive devices)`  
`0x000c 1    Error code`  
`0x000d 2    Reserved`  
`0x000f 1    Length of returned data section`  
`0x0010 ...  Returned data section`  