# Application Validation

Before a bootloader can safely transfer control to a new application, it must first verify the integrity and authenticity of the application's firmware. This process, known as **application validation**, is a critical safety feature of any robust bootloader system.

## The Importance of Validation

Without proper validation, the bootloader might unknowingly jump to a corrupted, incomplete, or malicious firmware image. This can lead to serious issues, including:
- **System Crashes:** A corrupted application can cause hard faults or send the processor into an infinite loop.
- **Unpredictable Behavior:** The device may operate erratically, with peripherals failing or logic executing incorrectly.
- **Bricking the Device:** If the faulty application prevents the bootloader from running on the next reset, it may become impossible to perform a new firmware update, rendering the device unusable.

Firmware corruption can occur for various reasons during an update process, such as sudden power loss, communication errors during data transfer, or an incomplete write operation.

A well-designed bootloader, upon detecting an invalid application, will abort the jump process and remain in bootloader mode. This allows it to safely await a new, valid firmware image, ensuring the device remains recoverable.

## Validation Strategy: The firmware signature

A simple, fast, and widely-used method for firmware validation is the **firmware signature** approach.<br>
This technique forms the basis of our validation strategy and can be extended with more advanced checks like:
- CRC integrity check 
- and application size verification.

The process works as follows:
1.  A constant, arbitrary 32-bit value, known as the "magic number," is chosen by the developer. This value acts as a unique signature for the application.
2.  This magic number is embedded within the application firmware at a fixed, known memory address. This is typically done using an **application header**.
3.  Upon startup, the bootloader reads the value from this specific address.
4.  It then compares this value to the expected magic number, which is hardcoded into the bootloader.
5.  If the numbers match, the bootloader considers the application valid and proceeds with the jump. If they do not match, the application is deemed invalid.

## The Application Header

To manage the magic number and other important metadata, a common data structure, the `app_header_t`, is defined. This header serves as a contract between the bootloader and the application.

To ensure consistency and prevent mismatches, **we will use the same header file (`app_header.h`) in both the bootloader and the application projects.**

### Header Structure

The header typically contains the following fields:

```c
typedef struct
{
    uint32_t magic;      // Magic number to identify a valid application
    uint32_t size;       // Size of the application firmware in bytes
    uint32_t crc;        // CRC checksum for integrity verification
    uint32_t version;    // Firmware version number
} app_header_t;
```

### Header Instance

In the application's source code, a constant instance of this structure is created. It is initialized with the chosen magic number and other relevant metadata. For this basic validation, only the magic number is required.

```c
#include "app_header.h"

#define APP_MAGIC_VALUE 0xDEADBEEF

__attribute__((section(".header")))
const app_header_t app_header =
{
    .magic   = APP_MAGIC_VALUE,
    .size    = 0, // To be populated by a post-build script
    .crc     = 0, // To be populated by a post-build script
    .version = 0  // Can be set manually or by a build system
};
```

The `__attribute__((section(".header")))` directive is crucial for placing this header instance at the specific memory location.<br>
The setup of this mechanism is detailed further in the documentation for application validation setup.