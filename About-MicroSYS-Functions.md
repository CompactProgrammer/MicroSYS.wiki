# About MicroSYS Functions
The MicroSYS functions are a set of services available to any program capable of pushing to the stack and invoking software interrupts.

# To access MicroSYS functions
* Put a kernel module ID in the AH register
* Put a module function in the AL register
* Push values to the stack and/or load registers as described in the function summary
* Prepare any buffers and strings if needed
* Call INT 0x21
* Look for any error indicators returned by MicroSYS