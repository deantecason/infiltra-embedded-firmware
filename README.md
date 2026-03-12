## Infiltra Firmware

Multi-target firmware for embedded wireless and hardware experimentation across ESP32/ESP8266-class boards and several integrated devices (M5Stack family, LilyGO variants, and related targets).

This repository includes multiple firmware flavors (including a headless/web-oriented build) plus supporting tooling/scripts and Raspberry Pi helper code.

---

### Repository layout (high level)

- `Infiltra Firmware/`: main interactive firmware project (PlatformIO-based)
- `Infiltra HeadLess Firmware/`: headless/web UI oriented firmware (PlatformIO-based)
- `Nodes/`: auxiliary node tooling (e.g. Raspberry Pi helpers)
- `LICENSE`: project license

If you’re new to the codebase, start by skimming:

- `Infiltra Firmware/platformio.ini`
- `Infiltra HeadLess Firmware/platformio.ini`
- board definitions under each project’s `Boards/`

---

### What it does (capabilities)

The feature set varies by target hardware and available radios/modules, but typically includes:

- **Sub‑GHz / CC1101**: capture/replay workflows and related utilities (where supported)
- **Wi‑Fi**: scanning/monitoring utilities and test workflows (hardware-dependent)
- **BLE**: discovery/advertising utilities (hardware-dependent)
- **IR**: learn/replay utilities and small databases
- **NRF24L01+**: basic link tests and experimentation

---

### Responsible use

This project can include functionality that interferes with networks/devices. Use it **only** on systems you own or have explicit permission to test, in compliance with local laws and policies.

---

### Build & flash (PlatformIO)

Both firmware projects are structured as PlatformIO projects.

1. Install PlatformIO (VS Code extension or CLI).
2. Open either `Infiltra Firmware/` or `Infiltra HeadLess Firmware/` as the project root.
3. Select an environment in `platformio.ini`.
4. Build and upload:

```bash
pio run
pio run -t upload
```

If your board requires special drivers/boot modes, follow the vendor’s documentation for entering flash mode.

---

### Development expectations

- **Keep commits small** and scoped to a single concern.
- **Prefer feature flags / per-target guards** when adding hardware-specific behavior.
- **Validate at least one constrained target** (e.g. lower flash/RAM) to avoid silent regressions.
- When changing shared modules, ensure both firmware flavors still build.

---

### Contributing

PRs are welcome. A good PR includes:

- a short problem statement (what/why)
- the affected targets/environments
- a minimal test plan (what you built/flashed and what you exercised)

---

### License

MIT. See `LICENSE`.

