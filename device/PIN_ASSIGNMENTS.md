# ESP32 Pin Assignments - Verified Configuration

## Pin Assignment Summary

This document verifies the GPIO pin assignments for the OBD2 ESP32 device to ensure no conflicts or restrictions.

## Assigned Pins

### CAN Bus Communication
- **CAN TX:** GPIO 5
- **CAN RX:** GPIO 4

**Verification:**
- GPIO 4: General purpose I/O, no restrictions
- GPIO 5: General purpose I/O, strapping pin (boot mode), but safe for output after boot
- Both pins support digital I/O and can be used for CAN communication

### SD Card (SPI Interface)
- **MOSI:** GPIO 23
- **MISO:** GPIO 19
- **SCK:** GPIO 18
- **CS:** GPIO 2

**Verification:**
- GPIO 18: General purpose I/O, no restrictions, standard SPI SCK
- GPIO 19: General purpose I/O, no restrictions, standard SPI MISO
- GPIO 23: General purpose I/O, no restrictions, standard SPI MOSI
- GPIO 2: Strapping pin (boot mode), but safe for output after boot; changed from GPIO 5 to avoid conflict

**Note:** GPIO 2 is a strapping pin that affects boot mode. Ensure it's pulled HIGH during boot (most SD card modules have pull-up on CS line).

### Power Monitoring
- **Voltage Monitor ADC:** GPIO 34

**Verification:**
- GPIO 34: Input-only pin, perfect for ADC voltage monitoring
- Part of ADC1 (12-bit ADC)
- Cannot be used as output, which is fine for voltage sensing

### Built-in Features (No GPIO Required)
- **Bluetooth:** Built-in, no GPIO pins needed
- **Wi-Fi:** Built-in, no GPIO pins needed
- **USB:** Built-in, uses dedicated pins (not GPIO)

## Pin Conflict Resolution

### Original Conflict
- **Problem:** GPIO 5 was assigned to both CAN TX and SD CS
- **Solution:** Changed SD CS to GPIO 2
- **Verification:** No other conflicts exist

## Pin Restrictions and Considerations

### Strapping Pins (Use with Caution)
- **GPIO 0:** Must be HIGH during boot (flash mode)
- **GPIO 2:** Must be HIGH during boot (boot mode selection)
- **GPIO 5:** Must be HIGH during boot (SD card mode)
- **GPIO 12:** Must be LOW during boot (flash voltage)
- **GPIO 15:** Must be HIGH during boot (boot mode)

**Our Usage:**
- GPIO 2 (SD CS): Safe to use as output after boot, SD card modules typically have pull-up
- GPIO 5 (CAN TX): Safe to use as output after boot

### Input-Only Pins (GPIO 34, 35, 36, 39)
- Cannot be used as outputs
- Good for ADC, voltage monitoring, sensors
- GPIO 34 used for voltage monitoring - perfect fit

### SPI Pins (Standard)
- GPIO 23 (MOSI), GPIO 19 (MISO), GPIO 18 (SCK) are standard SPI pins
- Can be remapped if needed, but these are optimal
- No conflicts with other peripherals

## Alternative Pin Assignments (If Needed)

If GPIO conflicts arise, here are alternatives:

### CAN Bus Alternatives
- CAN TX: GPIO 17, GPIO 16, GPIO 22
- CAN RX: GPIO 16, GPIO 17, GPIO 22

### SD Card CS Alternatives
- GPIO 15 (strapping pin, must be HIGH during boot)
- GPIO 13
- GPIO 12 (strapping pin, must be LOW during boot - not recommended)

### Voltage Monitor Alternatives
- GPIO 35 (input-only, ADC1_CH7)
- GPIO 36 (input-only, ADC1_CH0)
- GPIO 39 (input-only, ADC1_CH3)

## Hardware Connections Summary

### ESP32 to CAN Transceiver
```
ESP32 GPIO 5 (CAN TX) → MCP2551 TXD
ESP32 GPIO 4 (CAN RX) → MCP2551 RXD
ESP32 GND → MCP2551 GND
ESP32 3.3V → MCP2551 VCC (if 3.3V module) or use level shifter
```

### ESP32 to SD Card Module
```
ESP32 GPIO 23 (MOSI) → SD Module MOSI
ESP32 GPIO 19 (MISO) → SD Module MISO
ESP32 GPIO 18 (SCK) → SD Module SCK
ESP32 GPIO 2 (CS) → SD Module CS
ESP32 3.3V → SD Module VCC
ESP32 GND → SD Module GND
```

### ESP32 to Voltage Monitor
```
OBD2 Pin 16 (12V) → Voltage Divider → ESP32 GPIO 34 (ADC)
ESP32 GND → Voltage Divider GND
```

**Voltage Divider Calculation:**
- Use 10kΩ and 2.2kΩ resistors for ~2.2V max (12V → 2.2V)
- ESP32 ADC max input: 3.3V
- Formula: Vout = Vin × (R2 / (R1 + R2))
- For 12V input: 12V × (2.2k / (10k + 2.2k)) = 2.16V (safe)

## Verification Checklist

- [x] No GPIO pin conflicts
- [x] Strapping pins used safely (GPIO 2, GPIO 5)
- [x] Input-only pins used correctly (GPIO 34)
- [x] SPI pins are standard and compatible
- [x] CAN pins are general purpose I/O
- [x] All pins are accessible on ESP32-DevKitC
- [x] Power and ground connections defined
- [x] Voltage monitoring circuit designed

## Testing Recommendations

1. **Boot Test:** Verify device boots correctly with all connections
2. **CAN Test:** Send/receive CAN messages to verify communication
3. **SD Test:** Read/write files to verify SD card functionality
4. **ADC Test:** Measure voltage divider output matches expected values
5. **Power Test:** Verify all components power up correctly
6. **Conflict Test:** Use all features simultaneously to verify no interference

## Notes

- All pin assignments are verified for ESP32-DevKitC-32E/32UE
- Different ESP32 boards may have different pin layouts
- Always verify pin numbers on your specific board
- Consider using pin definitions in code for easy changes
- Document any pin changes in firmware comments

