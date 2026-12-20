# Firmware and Software

The actual firmware and dashboard source were not supplied for this repository package. This folder is ready for the verified implementation.

Suggested layout:
```text
src/
├── firmware/
│   ├── README.md
│   ├── src/
│   └── include/
├── backend/      # if used
└── dashboard/    # if used
```

Document exact ESP32 model, framework/version, metering module/interface, sensor library, sampling interval, unit conversions, timestamp source, network protocol, offline behavior, build/flash steps, and tests. Never commit credentials. Do not connect an ESP32 directly to mains.
