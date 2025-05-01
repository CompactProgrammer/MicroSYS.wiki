This API provides clipboard functionality, like adding, removing, and making changes to the clipboard.

## API Call Header
`Start Size Contents`  
`0x00  1    Length of header (16)`  
`0x01  1    Length of parameter section (0 if no parameters)`  
`0x02  8    API ID ('CLIPBRD ')`  
`0x0a  2    API function`  
`0x0c  4    Reserved`  
`0x10  ...  Parameters (varies by function)`

## 0x00: Initialize Clipboard
## 0x01: Create Entry
## 0x02: Open Entry
## 0x03: Close Entry
## 0x04: Delete Entry
## 0x05: Get/Set Size of Entry
## 0x06: Get Segment of Entry
## 0x07: Get ID of Most Recently Created Entry
## 0x08: List All Entries
## 0x09: Get/Set Data in Entry