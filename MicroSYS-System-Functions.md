This is a list of functions built in to the system.

There are two ways to call system functions. The first is to make a call header and call INT 0x20, and the other is to put the function in AX, put a pointer to the parameters in ES:SI, and call INT 0x21. Both ways return the same data.

## API Call Header
`Start Size Contents`  
`0x00  1    Length of header (16)`  
`0x01  1    Length of parameter section (0 if no parameters)`  
`0x02  8    API ID (all nulls defaults to this API, or use 'MICROSYS')`  
`0x0a  2    API function`  
`0x0c  4    Reserved`  
`0x10  ...  Parameters (varies by function)`

## 0x00: Terminate  
## 0x01: Device Input    
## 0x02: No-wait Device Input  
## 0x03: Get/Set Input Device  
## 0x04: Output Character  
## 0x05: Get/Set Output Device  
## 0x06: Output String  
## 0x07: Get Input Device Status  
## 0x08: Get/Set Default Disk  
## 0x09: Set INT Vector  
## 0x0a: Get/Set Date  
## 0x0b: Get/Set Time  
## 0x0c: Get MicroSYS Version  
## 0x0d: Terminate Stay Resident  
## 0x0e: Get Drive Information  
## 0x0f: Get Boot Drive  
## 0x10: Get Disk Free Space  
## 0x11: Load Program  
## 0x12: Execute Loaded Program  
## 0x13: Get Error Info  
## 0x14: Allocate Memory  
## 0x15: Free Memory  
## 0x16: Resize Memory Allocation  
## 0x17: Get Exit Code  
## 0x18: Create File  
## 0x19: Open File  
## 0x1a: Close File  
## 0x1b: Get/Set File Cursor  
## 0x1c: Read File  
## 0x1d: Write File  
## 0x1e: Delete File  
## 0x1f: Move File  
## 0x20: Get/Set File Flags  
## 0x21: Rename File  
## 0x22: Get/Set File Time  
## 0x23: Get/Set File Date  
## 0x24: Lock/Unlock File  
## 0x25: Commit File Data  
## 0x26: Get File Date & Time  
## 0x27: Append to File  
## 0x28: Get/Set Country  
## 0x29: Get Country Information