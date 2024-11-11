When MicroSYS starts up, it looks in the root folder of the boot disk for a file named CONFIG.SYS. If that file exists, it is read and processed as a list of configuration commands.

## Commands
**COMMAND - Function**  
BOOTPARAMS - Specify boot options  
COUNTRY - Set the country  
MODULE - Load module  
SHELL - Shell to execute  

## Special Characters
? - Place a question mark in a command (example: COUNTRY?=USA) to prompt the user whether to execute that command  
; - A semicolon at the start of a line indicates a comment.

## Ignoring CONFIG.SYS
When MicroSYS starts up, it will stay at the 'Starting MicroSYS...' screen for a couple seconds. Press 'C' and the 'Ignoring CONFIG.SYS' message will appear. CONFIG.SYS will be ignored and configuration variables will be set to default values.

## Stepping Through CONFIG.SYS
When MicroSYS starts up, it will stay at the 'Starting MicroSYS...' screen for a couple seconds. Press 'S' and you will be prompted whether to execute every command in the file.

## Example CONFIG.SYS File
COUNTRY=USA  
SHELL=COMMAND.APP  
MODULE=F0:\MODULEPATH\MODULE.MOD  
MODULE?=F0:\OPTIONAL\MODULE.MOD  