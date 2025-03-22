This header is always given to the device driver in ES:SI when making a request.

`Byte Size Contents`  
`0x00 1    Length of request header`  
`0x01 1    Length of request data`  
`0x02 1    Command code`  
`0x03 1    Error code`  
`0x04 4    Reserved`  
`0x08 ...  Request data`

Length of header: The length of the request header. This does not include request data.

Length of data: The length of the request data. The size of the return data should be placed here before return.

Command code: The [device request](https://github.com/CompactProgrammer/MicroSYS/wiki/Device-Requests) number.

Error code: Filled by device driver before return.

Request data: The data in the request. This contains all the parameters in a request. Data returned by the driver should be placed here before return.