# Application Header and Validation Logic Setup

For the bootloader to validate the application firmware, it needs a reliable way to access metadata about the application. This is achieved by using a dedicated **application header**.

## Locating the Application Header

The bootloader needs to know the exact location of this header to read its contents, which includes metadata like a "magic number", firmware version, and size.

### Fixed Address

The application header is placed at a **fixed and known flash memory address**. This ensures that the bootloader can locate it consistently, regardless of the size or content of the main application code. This fixed address is typically situated immediately after the bootloader's memory region and before the start of the application's code section. This strategic placement also helps protect the header from being accidentally overwritten during firmware updates.

### Linker Script Configuration

The specific address for the header is defined within the linker script. A dedicated memory region, often named `APP_HEADER`, is created for this purpose.

## Ensuring Header Placement

To ensure the compiler and linker place the header correctly, two key mechanisms are used:

### 1. Section Attribute

In the application code, a C `struct` representing the header is marked with a special compiler attribute. This attribute instructs the compiler to place the header object into a specific memory section, separate from the rest of the application's code and data.

For example, using GCC, the attribute would look like this:

```C
__attribute__((section(".header")))
```

Without this, the compiler would likely merge the header data into the standard `.rodata` or `.data` sections of the application, making it impossible for the bootloader to find at its fixed address.

### 2. Linker Script's `KEEP` Directive

Since the application code itself doesn't directly reference the header structure (only the bootloader does), the linker's optimization process might identify it as "unused" and discard it to save space.

To prevent this, the linker script must explicitly instruct the linker to retain this section. The `KEEP` directive is used for this purpose.

```C
.header :
{
    KEEP(*(.header))
} > APP_HEADER
```

This configuration tells the linker to find all input sections named `.header` (where our C struct was placed) and to merge them into a single output section also named `.header`, which is then placed at the address defined by the `APP_HEADER` memory region. The `KEEP` directive guarantees this section is not discarded.