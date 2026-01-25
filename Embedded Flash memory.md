
## Flash Memory in a Bootloader Context

The bootloader must carefully manage the MCU's flash memory to perform its duties. This involves several key operations:

-   **Reading:** The bootloader reads the application from flash to perform validation checks and to jump to it.
-   **Erasing:** Before a new firmware image can be written, the corresponding flash sectors must first be erased.
-   **Programming (Writing):** The bootloader writes the new firmware image, received over a communication channel like UART or USB, into the erased flash sectors.

## Further Reading

To learn more about how flash memory is used in this bootloader, refer to the following sections:

-   **[[Flash Layout]]**:
-   **[[Reading the Flash memory]]**:

## Key Characteristics

-   **Non-Volatile:** Unlike RAM, flash memory retains its contents even when power is removed. This is why it's used to store the program code.
-   **Block-Based Operations:** Flash memory is organized into **pages** and **sectors**. You can typically write to individual pages, but erasing can only be done on a whole sector at a time. This has significant implications for how firmware updates are performed.
-   **Limited Write/Erase Cycles:** Each flash sector has a finite lifespan and can only be erased and reprogrammed a certain number of times (typically 10,000 to 100,000 cycles) before it may become unreliable.
-   **Execute-In-Place (XIP):** Modern microcontrollers can execute code directly from flash memory, so the program doesn't need to be loaded into RAM first.