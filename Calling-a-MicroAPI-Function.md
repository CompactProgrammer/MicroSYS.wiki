To call a MicroAPI function, you must:
1. Put a pointer to the API call header in DS:SI
2. Execute `call 0x4000`
3. A pointer to the API return header is in DS:SI when the function returns

## API Call Header
The API call header contains the API to use, function of the API, and parameters of the function.  
`Start Size Contents`  
`0x00  1    Length of header (16)`  
`0x01  1    Length of parameter section (0 if no parameters)`  
`0x02  8    API ID`  
`0x0a  2    API function`  
`0x0c  4    Reserved`  
`0x10  ...  Parameters (the structure varies by API and function)`

## API Return Header
The API return header contains information on errors and returned data.  
`Start Size Contents`  
`0x00  1    Length of header (16)`  
`0x01  1    Length of data section (0 if no returned data)`  
`0x02  8    API ID`  
`0x0a  2    API function`  
`0x0c  2    Error code`  
`0x0e  2    Reserved`  
`0x10  ...  Returned data (the structure varies by API and function)`