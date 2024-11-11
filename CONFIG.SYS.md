When MicroSYS starts up, it looks in the root folder of the boot disk for a file named CONFIG.SYS. If that file exists, it is read and processed as a list of configuration commands.

## Commands
**COMMAND - Function**  
COUNTRY - Set the country  
MODULE - Load module  
SHELL - Shell to execute

## Ignoring CONFIG.SYS
When MicroSYS starts up, it will stay at the 'Starting MicroSYS...' screen for a couple seconds. Press 'C' and the 'Ignoring CONFIG.SYS' message will appear. CONFIG.SYS will be ignored and configuration variables will be set to default values.