# System Architecture

Smart Power Tracker explores ESP32-based electrical energy monitoring and analytics. This is a reference architecture; confirm each block against the actual build before representing it as implemented.

```text
AC load / monitored circuit
          |
          v
Certified isolated metering module
          | (UART / I2C / SPI / pulse, as supported)
          v
        ESP32
  - read and validate meter data
  - convert values into standard units
  - timestamp readings
  - publish using selected protocol
          |
     Wi-Fi / network
          v
 Local service / backend / broker
          v
 Dashboard and analytics
```

## Hardware layer
The metering module obtains measurements. Record its exact part number, topology, isolation rating, supported parameters, interface, and datasheet. The ESP32 should interface only with the appropriate isolated low-voltage side, following the manufacturer's documentation.

## Firmware responsibilities to consider
- Initialize the metering interface.
- Read supported values and reject invalid data.
- Convert values into standard units.
- Add a timestamp or sequence number.
- Publish readings using the selected communication protocol.
- Handle network loss/reconnection if applicable.
- Keep secrets out of source control.

## Design questions
1. Which exact metering module is used?
2. Does it report active power and cumulative energy directly?
3. Which values are supported?
4. What is the ESP32-to-meter interface?
5. Is time sourced from NTP, an RTC, or a server?
6. Is data sent via HTTP, MQTT, a local API, or another transport?
7. Where is data stored?
8. What happens during internet outages?
9. How are missing readings and duplicates handled?
10. What is the calibration process?

## Safety
Never interpret this diagram as permission to connect an ESP32 or exposed development board directly to mains. Use correctly rated isolated metering hardware and qualified review.
