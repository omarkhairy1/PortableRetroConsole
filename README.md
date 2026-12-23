# Portable Retro Console

Portable Retro Console is an STM32 handheld console that boots games from external flash cartridges and is powered by AAA batteries.

This repository contains the schematic, firmware, and source code for a demo game.

## Hardware Overview

| Item | Specification |
| --- | --- |
| MCU | STM32F401CCU6 (256 KB flash, 64 KB SRAM) |
| Display | ST7735S TFT, 128 × 160, RGB565 |
| Power | 3 × AAA (4.5 V nominal), AP2112K-3.3 LDO |
| Input | 8 tactile buttons plus reset button |
| Cartridge | External SPI flash, 6-pin socket |
| Programming | 3-pin SWD header |

## Getting Started

### Firmware

Flash `Firmware.bin` starting at `0x08000000`. The final flash sector, sector 5, is reserved for these pictures:

- **Splash screen** — `0x08020000`: displayed at startup and remains visible until the game has loaded.
- **Error screen** — `0x0802A000`: displayed if the system cannot load the game or detects a checksum error.

Each pictures is 40,960 bytes (see [TFT Screen](#tft-screen)).

### Clock Configuration

- CPU: 64 MHz
- Display and cartridge SPI (SPI1): 32 MHz
- General-purpose timers: 64 MHz (can be prescaled)

### TFT Screen

The display frame is 128 × 160 pixels in RGB565 format. Each pixel uses 2 bytes, so a frame is 40,960 bytes.

Pixel bytes are stored in swapped order. For example, to display the RGB565 color `0xFF56`, write `0x56FF` to the frame buffer.

### Game Development

The game image must be 20,480 bytes and placed at the beginning of the external flash cartridge. If the game is smaller, pad it to 20,480 bytes with a value of your choice (for example, 0xFF). Include the padding when calculating the CRC, and store that same padded image on the cartridge.

To calculate the CRC, set the first 4 bytes to `0x00`, then calculate the CRC over all 20,480 bytes. Store the resulting CRC in the first 4 bytes. See [CRC Verification](#crc-verification) for details.

Game code considerations:

- The game image is loaded at `0x2000B000`. This region holds the game code and its RAM.
- The game code’s stack pointer is initialized to `0x2000FFFC`.
- The system starts game code execution from the address stored at `0x2000B004` (4 bytes). The entry point must be a Thumb address, so set bit 0 of the address.
- The system writes the status of the 8 buttons to `0x2000FFFE` (1 byte). Bit 0 is `BUTTON_1`, bit 1 is `BUTTON_2`, and so on. The buttons are connected to input pull-up pins but the system inverts the readings before writing to the status byte, so expect active-high logic.
- The frame start address is `0x20001000`.
- The game code can request that the system sends the frame by issuing a supervisor call, for example: `asm("SVC 0x0");`. The SVC immediate value is ignored by the system.
- The frame is sent through SPI DMA, however it's advised not to write to the frame buffer until a confirmation is received.
- After a frame is sent successfully, the system writes `1` (confirmation) to `0x2000FFFF` (1 byte). The game code must clear this byte manually.
- The system writes the battery-voltage ADC measurement to `0x2000FFFD` (1 byte) on every frame send request. Check [Battery Voltage Calculation](#battery-voltage-calculation).
- Game code runs in unprivileged mode. It may use only unprivileged instructions and the memory regions listed in [Memory Regions](#memory-regions).

### Battery Voltage Calculation

The voltage can be calculated as follows:

`V = (B * 3.3) / (D * 255)`

where:

- B: value at `0x2000FFFD`
- D: voltage divider ratio calculated from the schematic (0.5 by default)

### CRC Verification

The MCU's CRC unit uses the fixed polynomial `0x04C11DB7` and an initial value of `0xFFFFFFFF`. It processes data in 32-bit words, with the most-significant byte of each word processed first.

The system verifies the game image as follows:

1. Save the first 4 bytes.
2. Replace the first 4 bytes with `0x00`.
3. Calculate the CRC over all 20,480 bytes.
4. Compare the calculated CRC with the saved value.
5. Execute the game if the values match; otherwise, display the error screen.

### Memory Regions

The system enforces MPU protections. Game (user) code can access these regions:

| Range | Access | Notes |
| --- | --- | --- |
| `0x20000000–0x20000FFF` | Read-only | System RAM |
| `0x20001000–0x2000FFFF` | Read/write | Frame buffer and game memory |
| `0x08000000–0x0803FFFF` | Read-only | STM32 flash |
| `0x40000000–0x40000FFF` | Read/write | TIM2, TIM3, TIM4, and TIM5 registers* |

\* Interrupts are disabled.

## Licenses

- Demo game: Unlicense
- Firmware: BSD 2-Clause
- Schematic: CERN-OHL-W
