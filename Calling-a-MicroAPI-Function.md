To call a MicroAPI function, you must:
1. Put a pointer to the API Call Header in DS:SI
2. Call INT 0x2f
3. A pointer to the returned data is in DS:SI

## API Call Header
The API call header contains the API to use, function of the API, and parameters of the function.  
`Start Size Contents`  
`0x00  1    Length of header (16)`  
`0x01  1    Length of parameter section (0 if no parameters)`  
`0x02  8    API ID`  
`0x0a  2    API function`  
`0x0c  2    Reserved`  
`0x10  ...  Parameters (the structure varies by API and function)`