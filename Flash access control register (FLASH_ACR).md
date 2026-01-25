# Flash Access Control Register (FLASH_ACR)

The `FLASH_ACR` is a crucial 32-bit register in STM32 microcontrollers that configures the performance of the embedded flash memory. It controls features like access latency and the prefetch buffer, which are essential for achieving maximum performance, especially at high CPU clock speeds.

-   **Address Offset:** `0x00`
-   **Reset Value:** `0x0000_0030`

## Register Bit-Field Layout

| Bits  | Field    | Access | Description                 |
| ----- | -------- | ------ | --------------------------- |
| 31–16 | Reserved | —      | Not used                    |
| 15–6  | Reserved | —      | Not used                    |
| 5     | PRFTBS   | r      | Prefetch buffer status      |
| 4     | PRFTBE   | rw     | Prefetch buffer enable      |
| 3     | HLFCYA   | rw     | Flash half-cycle access     |
| 2:0   | LATENCY  | rw     | Flash latency configuration |

## Bit Descriptions

### `PRFTBS` (Bit 5): Prefetch Buffer Status

This read-only bit indicates the current status of the prefetch buffer.
-   **`0`**: Prefetch buffer is disabled.
-   **`1`**: Prefetch buffer is enabled and active.

### `PRFTBE` (Bit 4): Prefetch Buffer Enable

Enabling the prefetch buffer can significantly improve performance. When enabled, the CPU fetches the next sequential instruction from flash while the current one is executing. This hides the latency of the flash access, allowing for faster code execution.
-   **`0`**: Prefetch buffer is disabled.
-   **`1`**: Prefetch buffer is enabled.

The prefetch buffer should be enabled whenever possible for optimal performance.

### `HLFCYA` (Bit 3): Flash Half-Cycle Access

This bit can be enabled to reduce power consumption at the cost of slightly slower access times. It is not commonly used when performance is the primary goal.
-   **`0`**: Half-cycle access is disabled.
-   **`1`**: Half-cycle access is enabled.

### `LATENCY` (Bits 2:0): Flash Latency

These bits are used to insert a specific number of **wait states** into flash memory read operations. As the system clock (`SYSCLK`) frequency increases, the flash memory may not be able to deliver data in a single clock cycle. Wait states are added to give the flash memory more time to respond, ensuring data is read correctly.

The required number of wait states is determined by the `SYSCLK` frequency:
-   **`000`**: Zero wait states. Use when `0 < SYSCLK <= 24 MHz`.
-   **`001`**: One wait state. Use when `24 MHz < SYSCLK <= 48 MHz`.
-   **`010`**: Two wait states. Use when `48 MHz < SYSCLK <= 72 MHz`.

**Note:** Failure to set the correct latency for a given clock speed will result in incorrect data being read from flash, leading to immediate system crashes or erratic behavior.
