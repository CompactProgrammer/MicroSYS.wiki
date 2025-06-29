The program info block is used to store the information and state of a program. It is always the first 256 bytes of the program segment. It should be at the start of the file.

## Structure
`Offset Size Contents`  
`0x0000 2    Reserved`  
`0x0002 2    Size of memory allocated to program in 16-byte paragraphs (0x1234 = 0x12340)`  
`0x0004 2    Segment of parent program (set by MicroSYS)`  
`0x0006 16   Opened file table (set to all 0's)`  
`0x0016 2    Relocatable segment (set by MicroSYS)`  
`0x0018 2    Exit code of child program (set by MicroSYS)`  
`0x001a 2    Return offset of parent program (set by MicroSYS)`  
`0x001c 2    Offset of start of program`  
`0x001e 98   Reserved`  
`0x0080 1    Length of command line arguments (set by MicroSYS)`  
`0x0081 127  Command line arguments (set by MicroSYS)`  