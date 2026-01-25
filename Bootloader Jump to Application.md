# Bootloader Jump to Application

After the bootloader has validated the application firmware, the final step is to transfer control to it. This "jump" is a critical procedure that must be executed carefully to ensure the application starts in a clean and predictable state.

## Understanding the Application Entry Point

For any Cortex-M microcontroller, the beginning of a firmware image is defined by its **vector table**. This table is crucial for the CPU to begin execution. The first two entries in the vector table are the most important for starting the application:

1.  **Initial Stack Pointer (MSP):** The first 4 bytes of the vector table define the initial value for the Main Stack Pointer (MSP).
2.  **Reset Handler Address:** The next 4 bytes contain the memory address of the **Reset Handler** function, which is the very first piece of code that runs.

To start the application, the bootloader must read these two values directly from the application's vector table, which is located at the start of the application's firmware region in flash memory.

## The Jump Sequence

The jump process involves several steps to ensure a clean transition.

### 1. System Cleanup

Before handing over control, the bootloader must dismantle its own runtime environment to prevent it from interfering with the application.

-   **Disable Global Interrupts:** All processor interrupts must be disabled. This is a critical step to prevent any of the bootloader's interrupt handlers (like a SysTick timer interrupt) from accidentally firing while the application is running, which may lead to a crash.
-   **De-initialize Peripherals:** The bootloader should de-initialize any peripherals it was using, such as UART, I2C, SPI, or timers. For instance, the SysTick timer, which is often used for delays or as a system tick, must be completely stopped and reset. The application will expect to configure these peripherals from a known, reset state.

### 2. Setting the Application's Stack Pointer

The bootloader retrieves the initial stack pointer value from the application's vector table (the first 4 bytes). It then manually sets the Main Stack Pointer (MSP) to this value. In CMSIS, this is done with the `__set_MSP()` intrinsic function.

```c
uint32_t app_stack_ptr = *(uint32_t *)APP_START_ADDRESS;
__set_MSP(app_stack_ptr);
```

### 3. Jumping to the Application's Reset Handler

Finally, the bootloader reads the application's reset handler address from the second entry in the vector table. It then performs an indirect jump to this address.

The address is cast to a function pointer, and then the function is called. This action transfers program control from the bootloader to the application's startup code.

```c
// Get the application's reset handler address
uint32_t app_reset_handler_addr = *(uint32_t *)(APP_START_ADDRESS + 4);

// Create a function pointer to the reset handler
void (*app_reset_handler)(void) = (void (*)(void))app_reset_handler_addr;

// Jump to the application
app_reset_handler();
```

## Post-Jump

- Once the jump is complete, the application's reset handler begins executing. 
- From this point forward, the system behaves as if it had just been powered on and started directly from the application's firmware.