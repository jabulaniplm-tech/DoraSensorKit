# Dora Sensor Kit Reverse Engineering Log

## Mission

Dora Sensor Kit is an open-source project to discover, identify and communicate with sensors on embedded robotics platforms without relying on third-party libraries.

---

# Log

## 2026-06-27

### Hardware Discovery

Initial I²C scan discovered six devices.

| Address | Status | Notes |
|---------|--------|-------|
| 0x29 | Under Investigation | Time-of-Flight sensor |
| 0x39 | Under Investigation | Optical sensor |
| 0x58 | Unknown | Investigation ongoing |
| 0x5C | Confirmed | LPS22HB Pressure Sensor |
| 0x68 | Under Investigation | IMU |
| 0x70 | Under Investigation | Hub / Controller |

---

### Achievements

- Built custom I²C scanner.
- Built register fingerprint tool.
- Confirmed LPS22HB using WHO_AM_I = 0xB1.
- Wrote first custom pressure driver.
- Measured:
  - Pressure
  - Internal temperature
  - Estimated altitude
- Confirmed that the TOF sensor uses 16-bit register addressing.
