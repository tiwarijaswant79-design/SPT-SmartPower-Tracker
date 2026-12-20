# Reading Data Format

This proposes a consistent structure. Adapt it to the values supported by the selected meter.

## Illustrative JSON record
```json
{
  "device_id": "spt-device-01",
  "timestamp": "2026-01-01T10:15:00Z",
  "voltage_v": 230.1,
  "current_a": 0.42,
  "active_power_w": 82.4,
  "power_factor": 0.85,
  "energy_kwh_total": 1.284,
  "frequency_hz": 50.0
}
```
This is an illustrative schema, **not a real project measurement**. Omit values unsupported by the meter.

| Field | Unit / type | Notes |
|---|---|---|
| `device_id` | String | Stable, non-secret ID |
| `timestamp` | ISO 8601 | Include timezone / UTC offset |
| `voltage_v` | V | RMS voltage, if supported |
| `current_a` | A | RMS current, if supported |
| `active_power_w` | W | Real/active power, not apparent power |
| `power_factor` | 0–1 | If supported |
| `energy_kwh_total` | kWh | Cumulative meter energy |
| `frequency_hz` | Hz | If supported |

## Data quality
- Keep units explicit.
- Do not replace invalid readings with zero.
- Represent missing data as null or omit unsupported fields.
- Record whether energy is meter-provided or integrated by firmware.
- Document sampling interval and rounding.
- Never include credentials or personal data.

## Energy calculation
When integrating active power samples: `Energy (kWh) = sum(Power in watts × elapsed seconds) / 3,600,000`. Use actual elapsed intervals for irregular sampling. For AC loads, do not assume `P = Vrms × Irms`; that gives apparent power unless power factor is 1.
