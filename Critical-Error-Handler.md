The INT 0x24 vector is set to the address of the code that will be executed when a module, application, device, or something else encounters an error.

## Actions
The normal critical error handler displays the error code and message and asked the user whether to **Ignore** or **Continue**.

### Ignore
Selecting ignore will just forget the error and continue the program from the point it encountered an error.
### Continue
Selecting continue will continue the program, but MicroSYS will return the error code and message. The program can do whatever it wants with this error.

## Stack Contents
By the time the error is displayed, the stack contains known values:

IP, CS, FLAGS - To return to the point where the error occurred  
AX, BX, CX, DX, SI, DI, BP, DS, ES - Registers before INT 0x24