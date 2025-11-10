# EV Battery SOH Testing Device

This folder contains all documentation and firmware for the ESP32-based portable diagnostic device that plugs into an EV's OBD2 port to estimate battery State of Health (SOH).

## Overview

The device is a portable ESP32-based diagnostic tool that:
- Plugs into the EV's OBD2 port on-demand (not permanently installed)
- Accesses battery data via OBD2/CAN bus (manufacturer-specific protocols)
- Collects battery parameters (SOC, voltage, current, temperature, cell voltages)
- Estimates battery State of Health (SOH) using multiple algorithms
- Stores measurement data on microSD card for record-keeping
- Communicates with the phone app via Bluetooth
- Designed for mechanics and car salespeople to take quick battery health measurements
- Enables informed decisions: mechanics can recommend battery swaps, salespeople can assess battery value

## Documentation

Quick navigation to all device documentation:

- **[BOM.md](BOM.md)** - Bill of Materials  
  Complete shopping list with part numbers, specifications, vendors, and prices. All components needed to build the device.

- **[PIN_ASSIGNMENTS.md](PIN_ASSIGNMENTS.md)** - GPIO Pin Configuration  
  Detailed pin assignments for ESP32 GPIO pins, verified for no conflicts. Includes:
  - CAN bus pins (GPIO 4, 5)
  - SD card SPI pins (GPIO 2, 18, 19, 23)
  - Voltage monitoring (GPIO 34)
  - Hardware connection diagrams

- **[IMPLEMENTATION_SUMMARY.md](IMPLEMENTATION_SUMMARY.md)** - Implementation Summary  
  Overview of the device implementation, including hardware and firmware details.

- **[EV_MODELS_RESEARCH.md](EV_MODELS_RESEARCH.md)** - EV Models Research  
  Research on which EV models have accessible battery data:
  - Vehicle-specific data accessibility
  - Recommended target vehicles (Nissan Leaf, Chevy Bolt)
  - Third-party tools reference (Leaf Spy, Scan My Tesla)

- **[CAN_PROTOCOLS_RESEARCH.md](CAN_PROTOCOLS_RESEARCH.md)** - CAN Bus Protocols  
  Manufacturer-specific CAN bus protocols for battery data:
  - Nissan Leaf protocol details
  - Chevy Bolt protocol details
  - Tesla protocol challenges
  - Implementation strategies

- **[SOH_PARAMETERS.md](SOH_PARAMETERS.md)** - SOH Estimation Parameters  
  Battery parameters accessible via OBD2/CAN bus:
  - Parameter descriptions and availability
  - Usefulness for SOH estimation
  - Data collection requirements
  - Parameter priority and combinations

- **[SOH_ALGORITHMS.md](SOH_ALGORITHMS.md)** - SOH Estimation Algorithms  
  Algorithms for estimating battery SOH:
  - Capacity fade analysis
  - Internal resistance estimation
  - Voltage curve analysis
  - Cell balance analysis
  - Charge/discharge efficiency
  - Combined multi-method approach

- **[.mdc/context.mdc](../.mdc/context.mdc)** - Research Context  
  Comprehensive technical research findings including:
  - OBD2 power specifications
  - ESP32 hardware details
  - CAN bus communication protocols
  - Power management strategies
  - Component compatibility notes

## Hardware Requirements

- ESP32-DevKitC-32E or 32UE development board
- OBD2 16-pin male connector
- MCP2551 or SN65HVD230 CAN transceiver
- LM2596S voltage regulator (12V to 3.3V)
- MicroSD card module (SPI interface)
- Various passive components (resistors, capacitors, diodes)
- See [BOM.md](BOM.md) for complete list

## Power Supply

- **Powered by OBD2 port** - Pin 16 provides 12V (500mA-1A typical)
- **No external battery needed** - OBD2 power is sufficient
- **Portable design** - Plug in when needed, unplug when done
- **No power management needed** - Device only used during active measurements

## Estimated Cost

- Basic build (perfboard): $30-50
- Production build (custom PCB): $40-70
- With 3D-printed enclosure: +$10-20

## Next Steps

1. **Order Components** - Use [BOM.md](BOM.md) as shopping list
2. **Design PCB** (optional) - Use KiCad or Eagle, or start with perfboard
3. **3D Print Enclosure** - Design case to fit OBD2 connector
4. **Assemble Hardware** - Follow pin assignments in [PIN_ASSIGNMENTS.md](PIN_ASSIGNMENTS.md)
5. **Review Implementation** - Check [IMPLEMENTATION_SUMMARY.md](IMPLEMENTATION_SUMMARY.md) for details
6. **Research Protocols** - Review [CAN_PROTOCOLS_RESEARCH.md](CAN_PROTOCOLS_RESEARCH.md) and [EV_MODELS_RESEARCH.md](EV_MODELS_RESEARCH.md)
7. **Understand Algorithms** - Study [SOH_ALGORITHMS.md](SOH_ALGORITHMS.md) and [SOH_PARAMETERS.md](SOH_PARAMETERS.md)
8. **Develop Firmware** - Arduino IDE with ESP32 board package
9. **Test** - Bench test first, then vehicle testing

## Firmware Development

Firmware will be developed using Arduino IDE with the ESP32 board package. Key features to implement:

- OBD2 protocol communication (ISO 15765-4 CAN)
- Manufacturer-specific CAN bus message parsing (Nissan Leaf, Chevy Bolt, etc.)
- Battery parameter collection (SOC, voltage, current, temperature, cell voltages)
- SOH estimation algorithms (multiple methods)
- SD card data logging (measurement records)
- Bluetooth communication protocol
- Quick measurement mode - collect and analyze battery data efficiently
- Real-time data collection and analysis for on-demand diagnostics

## Important Notes

- **Portable Use:** Device is designed for on-demand measurements, not permanent installation
- **Safety:** Include fuse (1A) and reverse polarity protection. Device must be READ-ONLY - never send commands that modify vehicle behavior
- **Testing:** Always test on bench with 12V power supply before using in vehicles
- **CAN Termination:** May need 120Ω resistor across CAN High/Low (check vehicle requirements)
- **Vehicle Compatibility:** Start with Nissan Leaf or Chevy Bolt (best documented). Other vehicles may require additional research
- **Enhanced OBD2 Adapter:** May need enhanced OBD2 adapter (not just basic ELM327) for some vehicles to access manufacturer-specific protocols
- **Direct CAN Access:** Some vehicles (like Tesla) may require direct CAN bus access, not just OBD2 port
- **Use Case:** Designed for mechanics and car salespeople to quickly assess battery health and make informed decisions

## Resources

- ESP32 Documentation: https://docs.espressif.com/projects/esp-idf/
- Arduino ESP32: https://github.com/espressif/arduino-esp32
- OBD2 Protocol: ISO 15765-4 (CAN-based)
- CAN Bus: MCP2551 or SN65HVD230 transceiver

