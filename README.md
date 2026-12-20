# Portable Retro Console
## Introduction
Portable Retro Console is an STM32F401CCU6-powered handheld console that uses an ST7735S TFT screen and runs on 3xAAA batteries.
In this repository, I've provided the schematic, firmware and a demo game source code.
## Firmware
Firmware.bin is to be flashed at 0x08000000 (sector 0). The last sector (sector 5) is reserved for the following images:
- Splash screen - 0x08020000: The first thing that shows up and remains until the game is loaded.
- Error screen - 0x0802A000: It appears when the system cannot load the game or when a checksum error is detected.

Each image is 40960 bytes (check TFT screen section).
## Clock
 - CPU runs at 64MHz
 - Screen & cartridge SPI (SPI1) runs at 32MHz
 - General-purpose timers run at 64MHz (can be prescaled)
## TFT Screen
The frame is 128×160 pixels with RGB565 color format (each pixel is represented in 2 bytes), so frames are 40960 bytes. The 2 bytes are swapped, so for example:
| Color code | Stored pixel |
| ------------ | ------------ |
| 0xFF56 | 0x56FF |
## Developing Games
The game has to be 20480 bytes placed at the start of the external FLASH (cartridge). If the game is smaller, apply padding like 0xFF for the CRC calculation.
The first 4 bytes have to be zeroed then CRC is calculated for the whole 20480 bytes, then the calculated result is placed in the first 4 bytes. More information about CRC is in the CRC verification section.

Game code considerations:
 - The game memory starts at 0x2000B000 - This memory includes the code and its "RAM"
 - The stack start address is at 0x2000FFFC
 - The frame is to be stored at 0x20001000
 - The batteries voltage ADC measurement is written by the system on 0x2000FFFD (BYTE)
 - The status of the 8 buttons is written by the system on 0x2000FFFE (BYTE) - The first bit indicates the status of BUTTON_1 and so on
 - The game code asks the system to send the frame though a supervisor call: ``asm("SVC 0x0");``
 - When a frame is sent successfully, the system writes a 1 at 0x2000FFFF (BYTE) - You have to manually clear it in the game code
 - The game code runs in restricted (unprivileged) mode and is limited to unprivileged instructions and the regions mentioned in the memory regions section
## CRC Verification
The MCU CRC unit uses the fixed polynomial 0x04C11DB7 and a reset value of 0xFFFFFFFF. It processes data in 32-bit words, with the word’s most-significant byte processed first. This is how the system verifies the game code after loading it:
 - Save the first 4 bytes
 - Replace the first 4 bytes with 0x00
 - Calculate CRC for the 20480 bytes
 - Compare the calculated value with the saved value
 - Execute the code if it's correct, otherwise show the error screen
## Memory Regions
The system enforces MPU protections, these are the accessible sections for the game (user) code:
| Range | Access Type | Notes |
| ------------ | ------------ | ------------ |
| 0x20000000 - 0x20000FFF | Read only | System RAM section |
| 0x20001000 - 0x2000FFFF | Read/Write | Frame & game memory sections |
| 0x08000000 - 0x0803FFFF | Read only | STM32 FLASH memory |
| 0x40000000 - 0x40000FFF | Read/Write | TIM2, TIM3, TIM4 & TIM5 registers* |
*Interrupts are disabled.
## Licenses
 - Demo - Unlicense
 - Firmware - BSD 2-Clause
 - Schematic - CERN-OHL-W
