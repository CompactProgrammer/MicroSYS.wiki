When a device driver recieves and invalid request or encounters an error during operation, the error code should be returned in the error code field of the [Device Request Header](https://github.com/CompactProgrammer/MicroSYS/wiki/Device-Request-Header).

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
`0xff Driver specific error`

On driver specific errors (0xff), a pointer to an error string terminated by '$' should be returned in the request data section of the request header.