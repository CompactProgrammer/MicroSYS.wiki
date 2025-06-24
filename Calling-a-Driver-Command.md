To call a device driver function, you must:
1. Fill out the registers how they should be on calling a command.
2. Call `INT 0x4f`
3. The registers should be how they are on return.

## Registers on Call
This is the state that the registers should be in when calling a command.  
`Reg   Contents`  
`AH    Command`  
`AL    Character to send (character devices)`  
`BX    Driver ID (character devices, all spaces if drive device)`  
`CX    Specific to command, check the command for what CX should be`  
`DX    Specific to command`  
`DS:SI Pointer to buffer (drive devices & I/O control)`  

## Registers on Return
This is be the state that the registers should be in on return.  
`Reg   Contents`  
`AH    Error code`  
`AL    Returned character (character devices)`  
`BX    Specific to command`  
`CX    Specific to command`  
`DX    Specific to command`  
`DS:SI Pointer to buffer (drive devices & I/O control)`  

## Pointer To Buffer
If the pointer to the buffer isn't needed for a command (example: check for media), you won't need the buffer.