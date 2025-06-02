This is a list of functions built in to the system.

To call these functions, put the function number in AH, put the parameters in the registers, and call `INT 0x40`.

## 0x00: Terminate  
## 0x01: Get/Set Default Disk  
## 0x02: Set INT Vector  
## 0x03: Get/Set Date  
## 0x04: Get/Set Time  
## 0x05: Get MicroSYS Version  
## 0x06: Terminate Stay Resident  
## 0x07: Get Drive Information  
## 0x08: Get Boot Drive  
## 0x09: Get Drive Free Space  
## 0x0a: Load Program  
## 0x0b: Execute Loaded Program  
## 0x0c: Allocate Memory  
## 0x0d: Free Memory  
## 0x0e: Resize Memory Allocation  
## 0x0f: Get Exit Code  
## 0x10: Get/Set Current Directory
## 0x11: Create File  
## 0x12: Open File  
## 0x13: Close File  
## 0x14: Append Blocks to File  
## 0x15: Read Blocks From File  
## 0x16: Write Blocks to File  
## 0x17: Delete Blocks From File  
## 0x18: Delete File  
## 0x19: Move File  
## 0x1a: Copy File  
## 0x1b: Get/Set File Attributes  
## 0x1c: Rename File  
## 0x1d: Get File Date & Time  
## 0x1e: Get Filesystem Info  