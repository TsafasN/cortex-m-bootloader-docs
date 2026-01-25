# STM32 Flash Memory Layout

The internal flash memory on STM32 microcontrollers is the primary non-volatile storage used for both application code and data. It is a sophisticated peripheral with a specific organization and a dedicated hardware interface for access.

## Flash Memory Organization

The flash memory is primarily divided into two main parts: the **Main Memory Block** and the **Information Block**.

### Main Memory Block

This is the largest part of the flash and is where user application code and constant data are stored. The size of the main block and its pages varies significantly depending on the STM32 product line and density:

*   **Low-density devices:** Up to 32 KB, organized in 1 KB pages.
*   **Medium-density devices:** Up to 128 KB, organized in 1 KB pages.
*   **High-density devices:** Up to 512 KB, organized in 2 KB pages.
*   **XL-density devices:** Up to 1 MB, organized in 2 KB pages.
*   **Connectivity line devices:** Up to 256 KB, organized in 2 KB pages.

### Information Block

This is a smaller, separate area of flash intended for storing system and configuration data. It is further divided into:

*   **System Memory:** Contains the factory-programmed system bootloader from STMicroelectronics, which allows for initial programming of the device over interfaces like UART or USB.
*   **Option Bytes:** A set of special registers that configure the low-level behavior of the microcontroller, such as read/write protection, watchdog settings, and boot modes.

## Flash Memory Interface (FLITF)

The FLITF is the hardware peripheral responsible for managing all interactions with the flash memory. Its key features include:

*   **Read Interface:** Provides the logic for the CPU to fetch instructions and data from flash. It includes a **prefetch buffer** (two 64-bit words) to improve performance by fetching instructions in advance.
*   **Program/Erase Controller:** Manages the complex and time-consuming operations of writing new data (programming) and clearing existing data (erasing) from flash memory.
*   **Option Byte Loader:** A dedicated mechanism for safely modifying the Option Bytes.
*   **Protection Mechanisms:** Includes hardware features for read and write protection to secure different areas of the flash memory from unauthorized access or modification.

## Memory Map

The following table provides a general overview of the memory map for the flash memory and its associated interface registers in a medium-density STM32 device. The exact addresses and sizes will vary for other device families.

|              Block               | Name          | Base Addresses            | Size (bytes) |
| :------------------------------: | ------------- | ------------------------- | ------------ |
|           Main Memory            | Page 0        | 0x0800 0000 – 0x0800 03FF | 1 K          |
|                                  | Page 1        | 0x0800 0400 – 0x0800 07FF | 1 K          |
|                                  | Page 2        | 0x0800 0800 – 0x0800 0BFF | 1 K          |
|                                  | Page 3        | 0x0800 0C00 – 0x0800 0FFF | 1 K          |
|                                  | Page 4        | 0x0800 1000 – 0x0800 13FF | 1 K          |
|                                  | ...           | ...                       | ...          |
|                                  | Page 31       | 0x0800 7C00 – 0x0800 7FFF | 1 K          |
|        Information Block         | System memory | 0x1FFF F000 – 0x1FFF F7FF | 2 K          |
|                                  | Option bytes  | 0x1FFF F800 – 0x1FFF F80F | 16           |
| Flash Memory Interface Registers | FLASH_ACR     | 0x4002 2000 – 0x4002 2003 | 4            |
|                                  | FLASH_KEYR    | 0x4002 2004 – 0x4002 2007 | 4            |
|                                  | FLASH_OPTKEYR | 0x4002 2008 – 0x4002 200B | 4            |
|                                  | FLASH_SR      | 0x4002 200C – 0x4002 200F | 4            |
|                                  | FLASH_CR      | 0x4002 2010 – 0x4002 2013 | 4            |
|                                  | FLASH_AR      | 0x4002 2014 – 0x4002 2017 | 4            |
|                                  | Reserved      | 0x4002 2018 – 0x4002 201B | 4            |
|                                  | FLASH_OBR     | 0x4002 201C – 0x4002 201F | 4            |
|                                  | FLASH_WRPR    | 0x4002 2020 – 0x4002 2023 | 4            |