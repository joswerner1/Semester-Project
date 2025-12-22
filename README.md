# Handheld Plastic Scanner

A portable NIR spectroscopy device for identifying plastic types, designed for recycling and waste sorting applications.

> **Note**: This is a fork/continuation of a master thesis project from DTU (Technical University of Denmark). See [Credits](#credits) for attribution.

## Overview

The Handheld Plastic Scanner uses Near-Infrared (NIR) reflectance spectroscopy combined with machine learning to identify different plastic types. It's designed for both residential recycling and industrial waste management.

### How it works

1. 8 NIR LEDs sequentially illuminate a plastic sample
2. A 24-bit ADC measures reflected light intensity at each wavelength
3. A TensorFlow Lite model classifies the plastic type
4. Results are displayed on the built-in RGB display

## Hardware Requirements

### Controller Board
- **LilyGo T-RGB** (ESP32-S3 with 2.1" round RGB display)
  - 16MB Flash, 8MB PSRAM
  - USB-C for programming and power

### Scanner Module (Breakout Board)
Connected via Qwiic/StemmaQT I2C cable:
- **NAU7802** - 24-bit ADC for reflectance measurement
- **TLC59208** - 8-channel LED driver
- **AS7341** - Color sensor (optional)
- **8 NIR LEDs** - Various wavelengths for spectroscopy

## Getting Started

### Prerequisites

- [PlatformIO](https://platformio.org/install) (VS Code extension or CLI)
- USB-C cable
- LilyGo T-RGB board

### Building the Firmware

1. Clone this repository:
   ```bash
   git clone https://github.com/weberel/handheld-scanner.git
   cd handheld-scanner/Firmware/PlatformIO
   ```

2. Build and upload:
   ```bash
   pio run -t upload
   ```

3. Monitor serial output:
   ```bash
   pio device monitor
   ```

### Project Structure

```
handheld-scanner/
├── Firmware/
│   └── PlatformIO/          # Main firmware (ESP32-S3)
│       ├── src/             # Source code
│       ├── include/         # Headers and ML model
│       └── boards/          # Custom board definitions
├── Hardware/
│   ├── Scanner/             # Breakout board schematics (KiCad)
│   └── Controller/          # Controller board schematics
└── CAD/                     # 3D models
```

## Hardware Documentation

See [Hardware/README.md](Hardware/README.md) for detailed information about:
- Scanner module design
- Controller module design
- Qwiic/StemmaQT connector pinout

## Technical Specifications

| Component | Specification |
|-----------|--------------|
| MCU | ESP32-S3 @ 240MHz |
| Display | 2.1" Round RGB (480x480) |
| ADC | NAU7802 (24-bit, I2C) |
| LED Driver | TLC59208 (8-channel PWM) |
| Power | 3.3V (Qwiic compatible) |
| Interface | USB-C, Qwiic/StemmaQT |

## Changes from Original PlasticScanner

- ADC changed from ADS1256 (SPI) to NAU7802 (I2C) for simpler interfacing
- Added AS7341 color sensor for enhanced identification
- Voltage reduced from 5V to 3.3V for Qwiic/StemmaQT compliance
- Updated to LilyGo T-RGB as the primary controller board

## Credits

This project is based on a master thesis from DTU (Technical University of Denmark) focused on improving plastic sorting and recycling through handheld spectroscopy devices.

Original concept: [PlasticScanner](https://plasticscanner.com/)

## License

See original project for license terms.

## Notes

- Mounting holes are M2 (ISO 7380)
