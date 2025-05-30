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
### Parameters
`Offset Size Contents`  
`0x00   1    Maximum allowed entries`  
### Returns
`Offset Size Contents`  
`0x00   2    Segment of entry table`  
`0x02   2    Offset of entry table`
### Info
Initializes the clipboard.
## 0x01: Create Entry
### Parameters
`Offset Size Contents`  
`0x00   2    Segment of data`  
`0x02   2    Offset of data`  
`0x04   2    Size of data`
### Returns
`Offset Size Contents`  
`0x00   1    Entry ID`
### Info
Creates an entry.
## 0x02: Open Entry
### Parameters
`Offset Size Contents`  
`0x00   1    Entry ID`  
### Returns
`Offset Size Contents`  
`0x00   2    Segment of entry`  
`0x02   2    Offset of entry`  
### Info
Opens an entry.
## 0x03: Close Entry
### Parameters
`Offset Size Contents`  
`0x00   1    Entry ID`  
### Returns
None
### Info
Closes an entry.
## 0x04: Delete Entry
### Parameters
`Offset Size Contents`  
`0x00   1    Entry ID`  
### Returns
None
### Info
Deletes an entry.
## 0x05: Get/Set Size of Entry
### Parameters
`Offset Size Contents`  
`0x00   1    0 to get, 1 to set`  
`0x01   1    Entry ID`  
`0x02   2    New size in KB (if setting)`  
### Returns
`Offset Size Contents`  
`0x00   2    Size in KB (if getting)`
### Info
Gets or sets the size of an entry.
## 0x06: Get Location of Entry
### Parameters
`Offset Size Contents`  
`0x00   1    Entry ID`  
### Returns
`Offset Size Contents`  
`0x00   2    Segment of entry`  
`0x02   2    Offset of entry`
### Info
Returns the location of an entry.
## 0x07: Get ID of Most Recently Created Entry
### Parameters
None
### Returns
`Offset Size Contents`  
`0x00   1    Entry ID`
### Info
Returns the ID of the most recently created entry.
## 0x08: List All Entries
### Parameters
None
### Returns
`Offset Size Contents`  
`0x00   2    Segment of entry table`  
`0x02   2    Offset of entry table`  
### Info
Returns the location of the entry table.
## 0x09: Get/Set Data in Entry
### Parameters
`Offset Size Contents`  
`0x00   1    0 to get, 1 to set`  
`0x01   1    Entry ID
`0x02   2    New segment of data (if setting)`  
`0x04   2    New offset of data (if setting)`  
### Returns
`Offset Size Contents`  
`0x00   2    Segment of data (if getting)`  
`0x02   2    Offset of data (in getting)`  
### Info
Gets or sets the data of an entry.