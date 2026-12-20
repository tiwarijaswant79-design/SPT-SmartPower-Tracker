# Test and Validation Plan

Complete this using the actual hardware. Record the instrument model, calibration status, circuit/load conditions, and test date.

## Safety and setup
- [ ] Confirm exact ESP32 and metering-module part numbers.
- [ ] Review datasheet and isolation ratings.
- [ ] Have mains-side installation reviewed/performed by a qualified person.
- [ ] Confirm the ESP32 connects only to the appropriate isolated low-voltage interface.
- [ ] Check enclosure, protection, power supply, and thermal behavior.

## Measurement comparison
Use a suitable reference energy meter or calibrated instrument.

| Condition | Reference | Smart Power Tracker | Difference | Notes |
|---|---:|---:|---:|---|
| Low load | [ ] | [ ] | [ ] | [ ] |
| Medium load | [ ] | [ ] | [ ] | [ ] |
| Higher load within module rating | [ ] | [ ] | [ ] | [ ] |
| Different load type | [ ] | [ ] | [ ] | [ ] |

Percentage error (when reference is non-zero): `abs(device - reference) / abs(reference) × 100`.

## Energy accumulation
- [ ] Record starting cumulative energy.
- [ ] Run a documented stable load for a known interval.
- [ ] Record ending cumulative energy.
- [ ] Compare the difference against the reference meter.
- [ ] Repeat to assess consistency.

## Connectivity tests (if applicable)
- [ ] Normal upload
- [ ] Wi-Fi disconnect / reconnect
- [ ] Missing or delayed readings
- [ ] Duplicate handling
- [ ] Time synchronization

## Report every result with date, board/module identifiers, firmware commit, reference instrument, load, duration, sample count, error, and limitations. Do not claim accuracy without repeatable documented comparisons.
