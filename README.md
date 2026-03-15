# PyroFlash

> **Beta v0.8 — Test thoroughly before production use.**

Interactive CLI tool for flashing firmware and configuring pyrotechnic devices (FM16 modules, Relay controllers, Aerosol units) via `PyroProtocolMaster.py`.

---

## Requirements

| Requirement | Detail |
|---|---|
| OS | Linux |
| User group | `dialout` (for serial port access) |
| Python tool | `PyroProtocolMaster.py` at `./fm16test/tools/` |
| Firmware files | Place `.uf2` files in `./current/` — **not committed to git** |

Add yourself to the `dialout` group if needed:

```bash
sudo usermod -aG dialout $USER
# Log out and back in for this to take effect
```

---

## Firmware Naming Convention

Firmware files must follow this naming pattern:

```
{device}_{version}.uf2
```

Examples:
- `fm16_1.2.3.uf2`
- `relay_0.9.1.uf2`
- `aerosol_1.0.0.uf2`

Place files in the `./current/` directory. The tool detects them automatically.

---

## Device Types

| Device | Type ID |
|---|---|
| FM16 | 3 |
| Relay | 6 |
| Aerosol | 7 |

Device types are hardcoded in `pyroflash.sh`.

---

## Quick Start

```bash
chmod +x pyroflash.sh
./pyroflash.sh
```

The script presents an interactive menu. Follow the on-screen prompts to select a device type, serial port, and operation.

---

## Features

- Interactive menu-driven interface — no flags required
- Auto-detects available serial ports
- Reads back device type and firmware version for verification
- Supports batch flashing across multiple connected devices
- Configurable device address assignment
- Status and diagnostics readout per device
- Detects firmware files from `./current/` by naming convention

---

## Repository Structure

```
PyroFlash/
├── pyroflash.sh        # Main script
├── current/            # Firmware directory (files not committed)
│   └── .gitkeep
├── CHANGELOG.md
├── LICENSE
└── README.md
```

`PyroProtocolMaster.py` is an external dependency located at `./fm16test/tools/` — not included in this repository.

---

## License

MIT — see [LICENSE](LICENSE).
