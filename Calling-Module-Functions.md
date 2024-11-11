Module functions are a set of services provided by a kernel module available to any program capable of pushing to the stack, writing to registers, and invoking software interrupts.

## To Access Module Functions
* Put a kernel module ID in the AX register
* Put the pointer to the name of a module function in the DS:SI register (the name should be a string terminated with '$')
* Push values to the stack and/or load registers as described in the function summary
* Prepare any buffers and strings if needed
* Call INT 0x21
* Look for any error indicators returned by the function