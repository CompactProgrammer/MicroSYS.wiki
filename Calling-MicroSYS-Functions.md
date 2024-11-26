MicroSYS functions are a set of services provided by the kernel available to any program capable of pushing to the stack and invoking software interrupts.

## To Access MicroSYS Functions
* Put a kernel function code in the AH register
* Push values to the stack as described in the function summary
* Prepare any buffers and strings if needed
* Call INT 0x21
* Look for any error indicators returned by the function