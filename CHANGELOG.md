# Changelog

All notable changes to PyroFlash will be documented here.

## [0.8.0-beta] - 2024

### Added
- Interactive menu-driven interface for device flashing and configuration
- Support for FM16 (type 3), Relay (type 6), and Aerosol (type 7) device types
- Firmware detection from `./current/` directory using `{device}_{version}.uf2` naming
- Serial port auto-detection and manual selection
- Device type readback and verification via PyroProtocolMaster.py
- Batch flashing support across multiple connected devices
- Configurable device address assignment
- Status and diagnostics readout per device

### Notes
- Beta release — test thoroughly before use in production environments
- PyroProtocolMaster.py must be present at `./fm16test/tools/`
- Firmware files are not included in this repository
