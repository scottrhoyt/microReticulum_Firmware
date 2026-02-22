# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Fork of RNode_Firmware integrating the [microReticulum](https://github.com/attermann/microReticulum) network stack to create self-contained standalone Reticulum mesh network nodes on LoRa radio hardware. Operates in two modes: HOST mode (acts as a KISS radio for a host-attached RNS) or TNC mode (runs embedded RNS as a Transport Node).

## Build System

PlatformIO with Arduino framework. Source and include directories are the project root (not `src/`).

### Common Commands

```bash
# Build a single board environment
pio run -e ttgo-t-beam
pio run -e heltec_wifi_lora_32_V3
pio run -e wiscore_rak4631

# Build and upload to connected device
pio run -e ttgo-t-beam -t upload

# Monitor serial output (115200 baud)
pio device monitor

# Build and package for distribution
pio run -e ttgo-t-beam -t package

# Build all environments
pio run

# Clean
pio run -t clean        # standard clean
pio run -t fullclean    # clean including libdeps
```

After uploading, `extra_script.py` automatically runs device provisioning via `rnodeconf` and updates the firmware SHA256 hash. Without the hash update, the device reports invalid firmware and won't fully initialize.

### Build Environments

Over 40 PlatformIO environments in `platformio.ini`. Each environment maps to a specific board + modem + frequency combination. Environments with `-local` suffix use symlinked local library paths for development against local microReticulum changes.

Key environment naming patterns:
- `ttgo-t-beam`, `ttgo-t-beam-sx1262` - T-Beam boards
- `heltec_wifi_lora_32_V2`, `V3`, `V4` - Heltec boards
- `ttgo-lora32-v1`, `v2`, `v21` - LilyGO T3 boards
- `wiscore_rak4631` - RAK nRF52 boards
- `lilygo-t3-s3`, `lilygo-t-deck` - ESP32-S3 boards

### Critical Build Flags

- `-DHAS_RNS` - Enables microReticulum network stack integration (enabled by default for all environments)
- `-DRNS_USE_FS` / `-DRNS_PERSIST_PATHS` - Filesystem persistence for RNS routing
- `-DBOARD_MODEL=BOARD_*` - Selects board hardware definition from `Boards.h`
- `-DMODEM=SX*` - Selects modem driver (SX1276, SX1262, SX1280)
- `-DNDEBUG` - Disables debug build (commented out by default)

## Architecture

### Code Organization

All source lives in the project root as `.ino`, `.h`, and `.cpp` files (inherited from RNode's Arduino sketch structure). No `src/` directory.

**Entry point:** `RNode_Firmware.ino` - Arduino `setup()` and `loop()`, KISS protocol handling, CSMA channel access, packet queue management, and microReticulum integration glue.

**Hardware abstraction layers:**
- `Boards.h` - Board model definitions, MCU detection, pin assignments, feature flags (`HAS_DISPLAY`, `HAS_BLUETOOTH`, `HAS_WIFI`, `HAS_PMU`, etc.)
- `Config.h` - Runtime configuration, LoRa parameters, CSMA parameters, operating modes, buffer sizes
- `Device.h` - Board-specific initialization sequences
- `Power.h` - Battery monitoring, PMU (XPowersLib), charging detection

**Modem drivers (one per LoRa chip family):**
- `sx126x.h/.cpp` - SX1262/SX1268 (sub-GHz, newer)
- `sx127x.h/.cpp` - SX1276/SX1278 (sub-GHz, classic)
- `sx128x.h/.cpp` - SX1280 (2.4 GHz)

**Communication interfaces:**
- `Framing.h` - KISS protocol framing constants
- `Bluetooth.h` / `BLESerial.h/.cpp` - Bluetooth Classic and BLE serial
- `Remote.h` - WiFi AP/STA mode with HTTP web server
- `Console.h` - Web-based console UI (served from SPIFFS/LittleFS)

**Peripheral support:**
- `Display.h` / `Graphics.h` - OLED (SSD1306, SH110X) and LCD (ST7789) display rendering
- `Input.h` - Button handling
- `FileSystem.h/.cpp` - LittleFS abstraction implementing RNS filesystem interface

**Utilities:**
- `Utilities.h` - FIFO buffers, EEPROM abstraction, Ed25519 signature validation, firmware hash verification
- `ROM.h` - EEPROM address map for device configuration storage
- `MD5.h/.cpp` - MD5 hashing

### Platform Support

Three MCU families, selected via `Boards.h` preprocessor conditionals:
- **ESP32 / ESP32-S3** (`PLATFORM_ESP32`) - Most boards, full feature set
- **nRF52840** (`PLATFORM_NRF52`) - RAK and Heltec T114 boards, BLE only, no WiFi
- **AVR ATmega** (`PLATFORM_AVR`) - Legacy RNode v1.0 (limited, no RNS)

nRF52 boards use custom board definitions in `boards/` and variant files in `variants/` (e.g., `variants/rak4630/`). The `extra_script.py` removes `--specs=nano.specs` from nRF52 link flags to enable C++ exceptions required by microReticulum.

### Conditional Compilation Pattern

Board-specific and feature-specific code is gated with `#ifdef`/`#if` throughout. Key guards:
- `HAS_RNS` - microReticulum stack integration
- `PLATFORM == PLATFORM_ESP32` / `PLATFORM_NRF52` - Platform-specific code
- `MCU_VARIANT == MCU_ESP32` / `MCU_NRF52` - MCU-specific code
- `MODEM == SX1276` / `SX1262` / `SX1280` - Modem-specific code
- `HAS_DISPLAY`, `HAS_BLUETOOTH`, `HAS_BLE`, `HAS_WIFI`, `HAS_PMU`, `HAS_SDCARD` - Feature toggles

### microReticulum Integration

When `HAS_RNS` is defined, `RNode_Firmware.ino` includes the microReticulum headers (`<Transport.h>`, `<Reticulum.h>`, `<Interface.h>`) and creates a `LoRaInterface` implementing `RNS::InterfaceImpl`. Packets flow between the radio modem and the RNS stack via queues. In TNC mode, the device runs as a full Reticulum Transport Node, routing packets independently.

RNS includes must come before local includes to avoid macro collisions (noted in source comments).

### Key Dependencies

- `attermann/microReticulum` - The core Reticulum network stack library
- `attermann/Crypto` - Custom crypto fork (Ed25519, SHA256)
- `ArduinoJson`, `MsgPack` - Serialization for RNS
- `Adafruit SSD1306`, `Adafruit SH110X` - Display drivers
- `XPowersLib` - Power management IC driver
- `Adafruit NeoPixel` - RGB LED control

## Firmware Release Process

1. Update microReticulum repo and increment package version if changed
2. `pio run -t fullclean`
3. `rm Release/*.zip Release/release.json`
4. `pio run -t package`
5. `python release_hashes.py > Release/release.json`
6. Upload Release files to GitHub release

## Device Installation

End users install via: `rnodeconf --autoinstall --fw-url https://github.com/attermann/microReticulum_Firmware/releases/`
