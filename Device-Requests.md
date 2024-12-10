### Standard Device Requests
0x00: Initialize device  
0x01: Read from device (if input device)  
0x02: Output to device (if output device)  
0x03: Verify  
0x04: Check for data from device  
0x05: Get device status (see below)  
0x06: Open device  
0x07: Close device  
0x08: Read from address  
0x09: Write to address

### Storage Device Requests
0x0a: Check for removable media  
0x0b: Read sectors  
0x0c: Write sectors  
0x0d: Verify sectors

### Get Device Status
This returns a status byte in the request data section of the [Request Header](https://github.com/CompactProgrammer/MicroSYS/wiki/Device-Request-Header).  
`Bit Contents`  
`0   Device output buffer contains data (can read from device)`  
`1   Device input buffer empty (can write to device)`  
`2-7 Reserved`