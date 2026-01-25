# Validation Checks Before Jumping

Before a bootloader transfers control to the main application, it is absolutely essential to perform a series of validation checks. These checks ensure that the application firmware stored in flash memory is present, intact, and safe to execute. Skipping this step can lead to catastrophic failure, including system crashes or even "bricking" the device, rendering it unrecoverable without a specialized programmer.

The primary goal is to only execute an application that is **valid, complete, and uncorrupted**.

This validation process is a cornerstone of secure boot mechanisms, over-the-air (OTA) updates, and any robust firmware upgrade system. Here are the key checks that should be performed.

## 1. Application Presence Check (Signature)

The first and most basic check is to verify the presence of a valid application. This is typically done by reading a **"signature"** from the application's header.

*   **What it is:** A predefined constant value (e.g., `0xDEADBEEF`) that is embedded at a fixed location in the application firmware.
*   **How it works:** The bootloader reads the value from the expected address and compares it to the signature hardcoded in the bootloader itself.
*   **Why it's important:** If the signature does not match, it strongly indicates that either no application has been programmed, the firmware is for a different product, or the image is severely corrupted. This check prevents the bootloader from jumping to an empty or random memory location.

## 2. Application Integrity Check (CRC or Checksum)

While the signature check confirms the application firmware presence, it does not guarantee that the application is complete or uncorrupted. A power loss during a firmware update could leave a valid header but a partially written application. To verify integrity, a **Cyclic Redundancy Check (CRC)** or a simpler checksum is used.

*   **How it works:**
    1.  During the build process, a post-build script calculates a CRC over the entire application binary.
    2.  This calculated CRC value is then written into the application's header.
    3.  The bootloader, at runtime, reads the application size from the header, and then re-calculates the CRC over the same application memory region.
    4.  It compares its calculated CRC with the CRC value stored in the header.
*   **Why it's important:** If the values match, it provides a very high degree of confidence that the application firmware on the flash is identical to the one that was originally built, and has not been corrupted.

## 3. Sanity Check on Entry Point

As a final safety measure, the bootloader should perform a sanity check on the application's primary entry points: the initial stack pointer and the reset handler address. These are the first two words of the application's vector table.

*   **Initial Stack Pointer:** The bootloader should verify that the application's initial stack pointer value points to a valid RAM address. For example, it must be within the device's RAM boundaries (e.g., between `0x20000000` and `0x20005000` for a device with 20KB of RAM). A stack pointer pointing outside of RAM is a definitive sign of corruption.
*   **Reset Handler Address:** The bootloader must ensure the application's reset handler address points to a valid location within the application's own region in flash memory. A reset handler pointing to the bootloader region, an invalid address, or an unaligned address indicates a corrupted vector table.

## Summary of Checks

A robust bootloader should perform these checks in order:

1.  **Check Appplication Signature:** Is the application valid?
2.  **Verify CRC/Checksum:** Is the application complete and uncorrupted?
3.  **Validate Stack Pointer:** Is the stack pointer pointing to RAM?
4.  **Validate Reset Handler:** Is the entry point address sane?

Only if all of these checks pass should the bootloader proceed with the jump to the application. If any check fails, the bootloader should remain in control, potentially entering a safe mode to await a new firmware update.
