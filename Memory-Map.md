## Main Map
**Address - Size - Contains**  
0x00000 - 4KB - IVT/BIOS/MicroSYS data area  
0x01000 - 24KB - Kernel  
0x07000 - 4KB - Bootloader  
0x08000 - 4KB - System buffer  
0x09000 - 4KB - System stack  
0x0a000 - 24KB - Kernel modules  
0x10000 - 576K - Program area  
0xa0000 - 384K - Video memory/BIOS  

## Kernel Map
0x1000 - 8KB - Kernel code  
0x3000 - 4KB - Loaded module table  
0x4000 - 2KB - Internal modules code  
0x4800 - 2KB - Reserved  
0x5000 - 8KB - Kernel buffer  