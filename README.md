# Portable Retro Console

A handheld retro game console built around the STM32F401CCU6, with a 128 × 160 ST7735S TFT display, eight buttons, and a three-AAA battery pack. The repository includes the KiCad schematic, the firmware, and a demo game.

## Features

- STM32F401CCU6 MCU running at 64 MHz
- 128 × 160 RGB565 TFT display over SPI1 at 32 MHz with DMA transfers
- Eight buttons plus a hardware reset button
- Removable external flash cartridge interface with CRC verification for game images
- Battery voltage monitoring through a resistor divider on ADC input PA0
- Three AAA batteries with a 3.3 V LDO regulator (AP2112K-3.3)

## Hardware Overview

| Item | Specification |
| --- | --- |
| MCU | STM32F401CCU6 (256 KB flash, 64 KB SRAM) |
| Display | ST7735S TFT, 128 × 160, RGB565 |
| Power | 3 × AAA (4.5 V nominal), AP2112K-3.3 LDO |
| Input | 8 tactile buttons plus reset (active-low, pull-up) |
| Cartridge | External SPI flash, 6-pin socket |
| Programming | 3-pin SWD header |

## Pinouts

### MCU Pin Assignments

| Pin | Signal | Function |
| --- | --- | --- |
| PA0 | ADC | Battery voltage measurement |
| PA1 | TFT_A0 | Display data/command select |
| PA2 | TFT_RESET | Display reset |
| PA3 | FLASH_CS | Cartridge chip select |
| PA4 | TFT_CS | Display chip select |
| PA5 | SCK | SPI1 clock (shared by display and cartridge) |
| PA6 | FLASH_MISO | SPI1 MISO (cartridge) |
| PA7 | MOSI | SPI1 MOSI (shared by display and cartridge) |
| PB0–PB7 | BUTTON_1–BUTTON_8 | Button inputs |

### Cartridge Connector

| Pin | Signal |
| --- | --- |
| 1 | +3V3 |
| 2 | GND |
| 3 | FLASH_CS |
| 4 | FLASH_MOSI |
| 5 | FLASH_MISO |
| 6 | FLASH_SCK |

### Display Connector (14-pin FPC)

| Pin | Signal |
| --- | --- |
| 2, 5, 13 | GND |
| 6 | RESET |
| 7 | A0 |
| 8 | SDA (MOSI) |
| 9 | SCK |
| 10, 11 | +3V3 |
| 12 | CS |
| 1, 3, 4, 14 | NC |

### Programmer Header

| Pin | Signal |
| --- | --- |
| 1 | SWDIO |
| 2 | SWCLK |
| 3 | GND |

## Getting Started

### Prerequisites

- ARM GCC Toolchain
- Flashing tool, for example OpenOCD, ST-LINK Utility, or STM32CubeProgrammer
- An ST-LINK or compatible SWD programmer
- A KiCad installation to view or modify the schematic

### Flashing the Firmware

Flash `Firmware.bin` to the start of flash memory at `0x08000000`.

The final flash sector, sector 5, is reserved for these images:

- **Splash screen** — `0x08020000`: displayed at startup and remains visible until the game has loaded.
- **Error screen** — `0x0802A000`: displayed if the system cannot load the game or detects a checksum error.

Each image is 40,960 bytes (see [TFT Screen](###tft-screen)).

### TFT Screen

The display frame is 128 × 160 pixels in RGB565 format. Each pixel uses 2 bytes, so a frame is 40,960 bytes.

Pixel bytes are stored in swapped order. For example, to display the RGB565 color `0xFF56`, write `0x56FF` to the frame buffer.

### Game Development

The game image must be 20,480 bytes and placed at the beginning of the external flash cartridge. If the game is smaller, pad it to 20,480 bytes with a value of your choice (for example, 0xFF). Include the padding when calculating the CRC, and store that same padded image on the cartridge.

To calculate the CRC, set the first 4 bytes to `0x00`, then calculate the CRC over all 20,480 bytes. Store the resulting CRC in the first 4 bytes. See [CRC Verification](###crc-verification) for details.

Game code considerations:

- The game image is loaded at `0x2000B000`. This region holds the game code and its RAM.
- The game code’s stack pointer is initialized to `0x2000FFFC`.
- The system starts game code execution from the address stored at `0x2000B004` (4 bytes). The entry point must be a Thumb address, so set bit 0 of the address.
- The system writes the battery-voltage ADC measurement to `0x2000FFFD` (1 byte).*
- The system writes the status of the 8 buttons to `0x2000FFFE` (1 byte). Bit 0 is `BUTTON_1`, bit 1 is `BUTTON_2`, and so on. The buttons are connected to input pull-up pins, but the system inverts the readings before writing to the status byte, so expect active-high logic.
- The frame start address is `0x20001000`.
- The game code can request that the system send the frame by issuing a supervisor call, for example: `asm("SVC 0x0");`. The SVC immediate value is ignored by the system.
- The frame is sent through SPI DMA. However, it's advised not to write to the frame buffer until a confirmation is received.
- After a frame is sent successfully, the system writes `1` to `0x2000FFFF` (1 byte) as a confirmation. The game code must clear this byte manually.
- Game code runs in unprivileged mode. It may use only unprivileged instructions and the memory regions listed in [Memory Regions](#memory-regions).

*The voltage can be calculated as follows:

`V = (B * 3.3) / (D * 255)`

where:

- B: value at `0x2000FFFD`
- D: voltage divider ratio from the schematic (0.5 by default)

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
| `0x20001000–0x2000FFFF` | Read/write | Frame and game memory |
| `0x08000000–0x0803FFFF` | Read-only | STM32 flash |
| `0x40000000–0x40000FFF` | Read/write | TIM2, TIM3, TIM4, and TIM5 registers* |

\* Interrupts are disabled.

## Licenses

- Demo game: Unlicense
- Firmware: BSD 2-Clause
- Schematic: CERN-OHL-W
