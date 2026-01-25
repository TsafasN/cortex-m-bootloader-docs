# Post-Jump Application Initialization

Once the bootloader has transferred control to the application, several critical initialization steps must be performed within the application's startup code to ensure it functions correctly.<br>
These steps are necessary because the application is not running from the default memory location (`0x08000000`) and the system state has been altered by the bootloader.

## 1. Vector Table Relocation

The most crucial step is to relocate the microcontroller's vector table. The Vector Table Offset Register (VTOR) must be updated to point to the application's vector table instead of the bootloader's.

### Why is this necessary?
- **Correct Interrupt Handling:** Without relocation, interrupt requests would trigger handlers in the bootloader's vector table.<br> Relocating the table ensures that the application's own interrupt service routines are called.
- **Correct Reset Behavior:** It ensures that any system reset that occurs while the application is running will correctly vector to the application's reset handler, allowing for a proper restart.

The new address for the VTOR is the start address of the application firmware.

## 2. Re-enabling Interrupts

The bootloader typically disables global interrupts before jumping to the application to ensure a safe transition.<br>
Therefore, the application must re-enable them as one of its first tasks.

## 3. System Clock Configuration

The bootloader may have configured the system clock for its own purposes.<br>
The application should not rely on this configuration. It is best practice for the application to re-configure the system clocks to its own specific requirements, ensuring predictable operation.