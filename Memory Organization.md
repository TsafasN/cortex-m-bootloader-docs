# Flash Memory Organization for a Bootloader

A critical aspect of designing a bootloader is carefully partitioning the microcontroller's flash memory. A well-defined memory map ensures that the bootloader and application can coexist without interfering with each other, and it facilitates a safe and reliable update process.

The flash memory is typically divided into three distinct regions:
1.  **Bootloader Region:** Contains the bootloader firmware itself.
2.  **Application Header Region:** A small, dedicated section for storing metadata about the application.
3.  **Application Region:** The main area where the application firmware resides.

## Key Principles

-   **No Overlap:** The memory regions must be contiguous and must never overlap.
-   **Bootloader at the Start:** The bootloader must always be located at the very beginning of the flash memory map (e.g., address `0x08000000` on most STM32 MCUs), as this is the default location where the CPU begins execution after a reset.
-   **Alignment for Erasure:** Memory regions must be aligned with the flash memory's page or sector boundaries. This is crucial because flash memory can only be erased in fixed-size blocks. The memory layout directly determines which areas can be erased during a firmware update.

## Region Design and Configuration

Let's consider an example using an **STM32F103RBT6** microcontroller, which has **128 KB** of Flash memory and **1 KB** pages.

### 1. Bootloader Region

It's a dangerous practice to allow the bootloader project to have an unrestricted view of the entire flash memory, as a bug could cause it to overwrite the application. To prevent this, we explicitly restrict the bootloader's memory space in its linker script.

-   **Action:** Allocate a fixed size for the bootloader, for example, **16 KB**.
-   **Implementation:** In the bootloader's linker script, define the `FLASH` memory region with a size of `16K`. This creates a link-time safety check; if the compiled bootloader ever exceeds this size, the linker will generate an error.

### 2. Application Header Region

This region holds critical metadata for application validation, such as the firmware size, a CRC checksum, a version number, and a signature. Since this header needs to be updated atomically with a new firmware image, it must reside in a region that can be erased independently of the main application.

-   **Action:** Allocate one full flash page for the header. On the STM32F103RBT6, this is **1 KB**.
-   **Reasoning:** Since the smallest erasable unit of flash is a page, giving the header its own page ensures that it can be updated without affecting adjacent regions.

### 3. Application Region

The remaining flash memory is allocated to the main application.

-   **Calculation:** Total Flash - Bootloader Size - Header Size = Application Size
    `128 KB - 16 KB - 1 KB = 111 KB`
-   **Action:** The application is given the final 111 KB of flash memory.

## Resulting Memory Map

This design leads to the following memory map for the STM32F103RBT6:

| Section            | Start Address | End Address   | Size    |
|--------------------|---------------|---------------|---------|
| Bootloader         | `0x0800_0000`  | `0x0800_3FFF`  | 16 KB   |
| App Header         | `0x0800_4000`  | `0x0800_43FF`  | 1 KB    |
| Application        | `0x0800_4400`  | `0x0801_FFFF`  | 111 KB  |

## Linker Script Configuration

These memory regions are defined in the linker scripts for both the bootloader and application projects.

#### Bootloader Linker Script

```ld
MEMORY
{
  RAM    (xrw) : ORIGIN = 0x20000000, LENGTH = 20K
  FLASH  (rx)  : ORIGIN = 0x08000000, LENGTH = 16K /* 16 KB for Bootloader */
}
```

| Section | Size      | Address     |
| ------- | --------- | ----------- |
| RAM     | 20 KB     | 0x2000_0000 |
| FLASH   | 16 kB ??? | 0x0800_0000 |

#### Application Linker Script

```ld
MEMORY
{
  RAM        (xrw) : ORIGIN = 0x20000000, LENGTH = 20K
  APP_HEADER (rx)  : ORIGIN = 0x08004000, LENGTH = 1K  /* 1 KB for App Header */
  FLASH      (rx)  : ORIGIN = 0x08004400, LENGTH = 111K /* 111 KB for Application */
}
```

| Section    | Size   | Address     |
| ---------- | ------ | ----------- |
| RAM        | 20 KB  | 0x2000_0000 |
| APP_HEADER | 1 KB   | 0x0800_4000 |
| FLASH      | 111 kB | 0x0800_4400 |
