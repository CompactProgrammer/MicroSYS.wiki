A device driver begins with this structure and this data stays in memory after installation.

`Offset Size Contents`  
`0      1    Device type`  
`1      2    Pointer to main code`  
`3      2    Relocatable code segment`  
`5      2    Relocatable data segment`  
`7      1    Attributes`  
`8      8    Device name`  
`16     1    Data required in 2KB blocks`

Device Type: The type of device this driver is for. Device types:  
`Byte Type`  
`0x00 Input device`  
`0x01 Output device`  
`0x02 Input/output device`  
`0x03 Storage device`

Pointer to main code: The pointer to the main driver code.

Relocatable code/data segment: Set both to 0, MicroSYS will set these segments.

Number of devices: The number of devices that the driver supports.

Attributes: Bits describing the driver.  
`Bit Attr`  
`0   Supports verify`  
`1   Supports check for data`  
`2   Supports open/close`  
`3   Requires initialization`  
`4   Supports read/write address`  
`5-7 Reserved`

Device name: The name of the device, padded with spaces. Example: `"EGATEXT "`

Data required: The minimum size of the data segment in 2KB blocks. The segment containing this memory allocation will be placed in ES. If required data is 0 then ES will be set to the code segment.