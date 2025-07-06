The driver table is a 2KB structure that contains information about each installed driver.

## Character Driver Table (0x0b000-0b7ff)
The character driver table contains the segments of the beginning of every driver. Below is the structure of an entry:

`Offset Size Contents`  
`0x0000 2    Segment of driver`  
`0x0002 8    Driver ID of driver`  

## Drive Mapping Table (0x0b800-0bfff)
The drive mapping table contains the segment and drive of every drive number. Below is the structure of an entry:

`Offset Size Contents`  
`0x0000 2    Segment of driver`  
`0x0002 1    Drive select`  

Every entry corresponds to a drive number. For example, entry 0 corresponds to drive 00, and entry 200 corresponds to drive C8.