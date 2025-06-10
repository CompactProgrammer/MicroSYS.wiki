This describes the two routines a driver uses: load and execute.

## Load
The load routine is called for the driver to save the call header and prepare for the execute routine. The pointer to the call header is in `DS:SI` when called, and the driver should save the call header somewhere in the memory allocated for it. The driver is not responsible for restoring the registers to their original values when done, MicroSYS handles it.

## Execute
The execute routine is called for executing the command requested. The pointer to the return header should be in `DS:SI` on return.