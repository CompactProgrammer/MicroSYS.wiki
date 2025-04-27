When a device driver recieves and invalid request or encounters an error during operation, the error code should be returned in AL.

`Code Error`  
`0x00 No error`  
`0x01 Invalid request`  
`0x02 Write protect violation`  
`0x03 Device not ready`  
`0x04 Unknown media`  
`0x05 Sector not found`  
`0x06 Write error`  
`0x07 Read error`  
`0x08 Unknown failure`  
`0x09 Bad request header structure`  
`0x0a Initialization error`  
`0x0b No data available`  
`0xff Other error`