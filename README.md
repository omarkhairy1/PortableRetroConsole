# Portable Retro Console
## Introduction
Portable Retro Console is an STM32F401CCU6-powered handheld console that uses an ST7735S TFT screen and runs on 3xAAA batteries.
In this repository, I've provided the schematic, firmware and a demo game source code.
## Specs
 - CPU runs at 64MHz
 - Screen SPI runs at 32MHz
 - Timers run at 64MHz (can be prescaled)
## Boot Loader
Firmware.bin is to be flashed at 0x08000000 (sector 0). The last sector is reserved for the following images:
- Splash screen: The first thing that shows up and remains until the game is loaded - store at 0x08020000 (40960 bytes).
- Error screen: It appears when it cannot load the game or when a checksum error is detected - store at 0x0802A000 (40960 bytes).
## Developing Games
The game code has to be 20480 bytes placed at the start of the external FLASH (cartridge). If the game is smaller, apply padding because of the the CRC32 check below.
The first 4 bytes have to be zeroed then CRC32 is calculated for the whole 20480 bytes, 4 bytes at a time, then place the CRC32 result in place of the first 4 bytes.
How checksum verification works:
 - Save the first 4 bytes
 - Replace the first 4 bytes with 0x00
 - Calculate CRC32 for the 20480 bytes - 4 bytes at a time
 - Compare the calculated value with the saved value
 - Execute the code if it's correct, otherwise show error screen
Game code considerations:
 - The stack start address is at 0x2000FFFC
 - The batteries voltage ADC measurement is given at 0x2000FFFD (BYTE)
 - The status of the 8 buttons is recorded on 0x2000FFFE (BYTE) - The first bit indicates the status of BUTTON_1 and so on
 - The game code asks the core to send the frame though a supervisor call: ``asm("SVC 0x0");``
 - When a frame is sent successfully, a one is place at 0x2000FFFF (BYTE) - You have to manually clear it in the game code
 - The game code runs in restricted (unprivileged) mode and is limited to unprivileged instructions and the memory regions mentioned in the memory regions section
## TFT Screen
The frame is 128×160 pixels with RGB565 color format (each pixel is represented in 2 bytes). The 2 bytes are swapped, so for example:
| Color code | Stored pixel |
| ------------ | ------------ |
| 0xFF56 | 0x56FF |
## Memory Regions
The boot loader enforces MPU protections, these are the accessible sections for the game (user) code:
| Range | Access Type | Notes |
| ------------ | ------------ | ------------ |
| 0x20000000 - 0x20000FFF | Read only | Boot loader RAM section |
| 0x20001000 - 0x2000FFFF | Read/Write | Game code + its "RAM" section* |
| 0x08000000 - 0x0807FFFF | Read only | STM32 FLASH memory |
| 0x40000000 - 0x40000FFF | Read/Write | TIM2, TIM3, TIM4 & TIM5 registers** |

*Developer can organize "code" and "RAM" sections as they see fit.

**Interrupts are disabled.
## Licenses
 - Demo - Unlicense
 - Firmware - BSD 2-Clause
 - Schematic - CERN-OHL-W
