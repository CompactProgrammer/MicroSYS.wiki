This is the table that specifies what memory is allocated and free. Below is the structure of an entry:

`Offset Size Contents`  
`0x0000 1    Length of entry (8)`  
`0x0001 1    Entry flags`  
`0x0002 2    Start of allocation (in 16-byte paragraphs, 0x1234 = 0x12340)`  
`0x0004 2    Size of allocation (in 16-byte paragraphs)`  
`0x0006 2    Reserved`  

### Flags
`Bit Flag`  
`0   Allocated/free (1 = allocated, 0 = free)`  
`1   System`  
`2   Can be resized`  
`3   Code/data (1 = code, 0 = data)`  
`4-7 Reserved`  

## Manipulating Allocations
There are three system functions that let you manipulate memory allocations: [allocate](https://github.com/CompactProgrammer/MicroSYS/wiki/MicroSYS-System-Functions#0x0a-allocate-memory), [free](https://github.com/CompactProgrammer/MicroSYS/wiki/MicroSYS-System-Functions#0x0b-free-memory), and [resize](https://github.com/CompactProgrammer/MicroSYS/wiki/MicroSYS-System-Functions#0x0c-resize-memory-allocation).