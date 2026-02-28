# AGENTS.md

## Cursor Cloud specific instructions

This repository (**WiFiX-DualBand-Deauther**) is a **hardware/firmware distribution** project, not a software application. It contains:

- Pre-compiled `.bin` firmware files for ESP32 and RTL8720DN (BW16) microcontrollers
- Windows-only flashing tools (`.exe` binaries and a `.bat` script)
- Gallery images and documentation (`README.md`)

**There is no source code, build system, package manager, test suite, or runnable application.** The firmware is pre-compiled and intended to be flashed onto physical hardware via USB using the Windows flasher tool.

### What you cannot do in this environment

- **Lint/test/build**: No linter, test framework, or build tool exists.
- **Run the application**: The firmware runs on ESP32/BW16 hardware. The flasher requires Windows and a USB-connected microcontroller.
- **Install dependencies**: There are no dependency files (`package.json`, `requirements.txt`, `Makefile`, etc.).

### If source code is added in the future

If Arduino/ESP-IDF source code (`.ino`, `.cpp`, `.h`) is added, you would need:
- Arduino CLI or ESP-IDF toolchain for building
- `esptool.py` (Python) for flashing (Linux-compatible alternative to the Windows `.exe`)
