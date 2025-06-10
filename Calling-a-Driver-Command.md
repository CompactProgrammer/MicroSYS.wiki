To call a device driver function, you must:
1. Put a pointer to the driver call header in `DS:SI`
2. Call `INT 0x4f`
3. A pointer to the driver return header is in `ES:DI` when the function returns

## Driver Call Header
The driver call header contains the driver to use, function of the driver, and parameters of the function.  
`Start Size Contents`  
`0x00  1    Length of header (16)`  
`0x01  1    Length of parameter section (0 if no parameters)`  
`0x02  8    Driver ID`  
`0x0a  2    Driver command`  
`0x0c  4    Reserved`  
`0x10  ...  Parameters (the structure varies by driver and function)`

## Driver Return Header
The driver return header contains information on errors and returned data.  
`Start Size Contents`  
`0x00  1    Length of header (16)`  
`0x01  1    Length of data section (0 if no returned data)`  
`0x02  8    Driver ID`  
`0x0a  2    Driver command`  
`0x0c  2    Error code`  
`0x0e  2    Reserved`  
`0x10  ...  Returned data (the structure varies by driver and function)`