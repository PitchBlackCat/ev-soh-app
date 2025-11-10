# EV Battery SOH Testing Device - Detailed Bill of Materials

**Note:** This BOM is for an ESP32-based device that plugs into an EV's OBD2 port to estimate battery State of Health (SOH). The hardware is similar to a standard OBD2 reader but focuses on EV battery diagnostics.

## Power Analysis

**OBD2 Port Power Capabilities:**
- Pin 16 provides 12V power (typically 500mA-1A, varies by vehicle)
- Power is available even when vehicle is off (can drain battery)
- **Conclusion:** OBD2 port CAN power the device, but power management is critical

**Power Requirements:**
- ESP32: ~80-240mA active, ~10µA deep sleep
- CAN transceiver: ~5-10mA
- MicroSD: ~15-50mA when active
- **Total active:** ~100-300mA (well within OBD2 limits)
- **No external battery needed** - OBD2 power is sufficient with proper power management

## Detailed Bill of Materials

### 1. ESP32 Development Board

**Recommended:** ESP32-DevKitC-32E or ESP32-DevKitC-32UE

- **Part Number:** ESP32-DevKitC-32E (or similar)
- **Features:**
  - ESP32-WROOM-32E module (4MB flash)
  - Built-in Bluetooth Classic & BLE
  - Built-in Wi-Fi
  - USB-to-Serial (CP2102 or CP2104) for programming
  - Arduino IDE compatible
  - OTA update support
- **Alternative:** ESP32-DevKitC-32UE (8MB flash, more storage)
- **Price Range:** $8-15
- **Vendor:** SparkFun, Adafruit, AliExpress, Amazon
- **Product Links:**
  - SparkFun: ESP32 Thing Plus
  - Adafruit: ESP32 Feather V2
  - Generic: ESP32-DevKitC-32E (AliExpress/Amazon)

### 2. OBD2 Connector (Male, 16-pin)

**Recommended:** Standard OBD2 Male Connector with Cable

- **Type:** OBD-II 16-pin male connector
- **Features:**
  - Standard SAE J1962 connector
  - Pre-wired cable (6-12 inches recommended)
  - All 16 pins accessible
- **Price Range:** $3-8
- **Vendor:** Amazon, AliExpress, automotive parts suppliers
- **Search Terms:** "OBD2 male connector 16 pin cable"

### 3. CAN Bus Transceiver

**Recommended:** MCP2551 CAN Transceiver Module

- **Part Number:** MCP2551 (or SN65HVD230 as alternative)
- **Type:** Module/breakout board (easier than bare IC)
- **Features:**
  - 5V tolerant (works with ESP32 3.3V logic)
  - High-speed CAN (up to 1Mbps)
  - Automotive grade
- **Alternative:** SN65HVD230 (3.3V native, lower power)
- **Price Range:** $2-5
- **Vendor:** SparkFun, Adafruit, AliExpress
- **Product Links:**
  - SparkFun: CAN Bus Transceiver Breakout - MCP2551
  - Generic: MCP2551 CAN Transceiver Module (AliExpress)
- **Note for EV Battery Testing:** May need to access multiple CAN buses (Powertrain CAN for battery data). Consider dual CAN transceiver setup for advanced applications.

### 3a. Enhanced OBD2 Adapter (Optional but Recommended)

**For Advanced Vehicle Support:**

- **Type:** Enhanced ELM327 or OBDLink adapter
- **Features:**
  - Supports UDS (Unified Diagnostic Services)
  - Manufacturer-specific protocol support
  - Better compatibility with EV battery diagnostics
- **Alternatives:**
  - OBDLink MX+ (professional grade)
  - Enhanced ELM327 with UDS support
- **Price Range:** $50-200
- **Vendor:** OBDLink, Amazon, automotive diagnostic suppliers
- **Note:** Basic ELM327 may work for Nissan Leaf, but enhanced adapter recommended for Chevy Bolt and other vehicles requiring UDS protocol

### 4. Voltage Regulator (12V to 3.3V)

**Recommended:** LM2596S DC-DC Buck Converter Module

- **Part Number:** LM2596S-3.3V module
- **Specifications:**
  - Input: 7-40V DC
  - Output: 3.3V (adjustable module, set to 3.3V)
  - Current: Up to 3A (more than enough)
  - Efficiency: ~80-90%
- **Alternative:** AMS1117-3.3 (linear, less efficient but simpler)
- **Price Range:** $1-3
- **Vendor:** Amazon, AliExpress, eBay
- **Search Terms:** "LM2596 buck converter 3.3V module"

### 5. MicroSD Card Module

**Recommended:** MicroSD Card Adapter Module (SPI Interface)

- **Type:** Standard SPI MicroSD card module
- **Features:**
  - 3.3V/5V compatible
  - SPI interface (compatible with ESP32)
  - Level shifting built-in
  - Card detection pin
- **Price Range:** $1-3
- **Vendor:** Amazon, AliExpress, SparkFun
- **Product Links:**
  - SparkFun: MicroSD Transflash Breakout
  - Generic: MicroSD Card Module SPI (AliExpress/Amazon)

### 6. MicroSD Card

**Recommended:** SanDisk Ultra or Samsung EVO

- **Capacity:** 8GB minimum, 16-32GB recommended
- **Type:** Class 10 or higher
- **Format:** FAT32
- **Price Range:** $5-15
- **Vendor:** Amazon, Best Buy, electronics stores
- **Product Links:**
  - SanDisk Ultra 16GB MicroSDHC
  - Samsung EVO Plus 32GB MicroSDHC

### 7. Power Management Components (Optional but Recommended)

**For Auto-Shutdown/Battery Protection:**

- **Voltage Monitor:** LM393 Comparator Module (or use ESP32 ADC)
- **MOSFET:** IRF540N or similar N-channel MOSFET (for power switching)
- **Purpose:** Monitor battery voltage, auto-shutdown when vehicle off
- **Price Range:** $2-5 total
- **Vendor:** AliExpress, Amazon
- **Search Terms:** "LM393 comparator module", "IRF540N MOSFET"

### 8. Passive Components

**Resistors:**
- 10kΩ resistors (2-3 pieces) - Pull-up/pull-down, voltage divider (R1)
- 2.2kΩ resistor (1 piece) - Voltage divider (R2) for 12V monitoring
- 120Ω resistor (1 piece) - CAN bus termination (if needed)
- 220Ω resistors (3 pieces) - LED current limiting (if using LEDs)
- **Price Range:** $1-2
- **Vendor:** Amazon, AliExpress, electronics suppliers

**Capacitors:**
- 100µF 16V electrolytic (2 pieces) - Power supply filtering
- 10µF ceramic (2 pieces) - Decoupling
- 0.1µF ceramic (4-5 pieces) - Decoupling
- **Price Range:** $2-3
- **Vendor:** Amazon, AliExpress, electronics suppliers

**Diodes:**
- 1N4007 or similar (1 piece) - Reverse polarity protection
- **Price Range:** $0.50
- **Vendor:** Amazon, AliExpress, electronics suppliers

### 9. PCB/Prototyping Board

**Option A:** Perfboard/Protoboard
- **Type:** Perfboard or stripboard
- **Size:** ~50x70mm (fits in enclosure)
- **Price Range:** $2-5
- **Vendor:** Amazon, AliExpress, electronics suppliers

**Option B:** Custom PCB (Recommended for production)
- **Design:** KiCad or Eagle
- **Manufacturing:** JLCPCB, PCBWay, OSH Park
- **Price Range:** $10-30 for 5 boards
- **Vendor:** JLCPCB.com, PCBWay.com, OSH Park

### 10. Enclosure

**Recommended:** Custom 3D-Printed Enclosure

- **Material:** PLA or PETG (heat resistant)
- **Design Requirements:**
  - Fits OBD2 connector
  - Accommodates all components
  - USB port access for programming
  - Ventilation holes
  - Mounting points
- **Alternative:** Off-the-shelf project box (modify as needed)
- **Price Range:** $5-20 (3D printing) or $10-30 (custom box)
- **Vendor:** 3D printing services, local makerspace, Amazon

### 11. Connectors and Wiring

- **Jumper wires:** Male-to-male, male-to-female (assorted)
- **Header pins:** 2.54mm pitch (for modules)
- **Wire:** 22-24 AWG stranded wire
- **Heat shrink tubing:** Various sizes
- **Price Range:** $5-10
- **Vendor:** Amazon, AliExpress, electronics suppliers

### 12. Fuse and Protection

- **Fuse:** 1A automotive fuse with holder
- **Purpose:** Protect vehicle's electrical system
- **Price Range:** $2-5
- **Vendor:** Amazon, automotive parts stores
- **Search Terms:** "automotive fuse 1A holder"

### 13. Status LEDs (Optional)

- **LEDs:** 3mm or 5mm (Red, Green, Blue)
- **Resistors:** 220Ω (3 pieces) for LED current limiting
- **Purpose:** Power, Bluetooth, SD card status
- **Price Range:** $2-3
- **Vendor:** Amazon, AliExpress, electronics suppliers

## Total Estimated Cost

- **Basic Build (perfboard):** $30-50
- **Production Build (custom PCB):** $40-70
- **With 3D-printed enclosure:** +$10-20

## Pin Connections Summary

**ESP32 GPIO Assignments (Verified - No Conflicts):**
- CAN TX: GPIO 5
- CAN RX: GPIO 4
- SD Card SPI:
  - MOSI: GPIO 23
  - MISO: GPIO 19
  - SCK: GPIO 18
  - CS: GPIO 2 (changed from GPIO 5 to avoid conflict)
- Bluetooth: Built-in (no GPIO needed)
- USB: Built-in (for programming)
- Power Monitor ADC: GPIO 34 (ADC1_CH6, input only)

**OBD2 Pin Connections:**
- Pin 16: 12V Power (to voltage regulator input via fuse)
- Pin 4: Ground
- Pin 5: Ground
- Pin 6: CAN High (to CAN transceiver)
- Pin 14: CAN Low (to CAN transceiver)

## Power Management Strategy

1. **Deep Sleep Mode:** ESP32 enters deep sleep when vehicle is off
2. **Wake Triggers:** 
   - CAN bus activity (if supported)
   - Periodic wake (every 10-30 minutes to check status)
   - Bluetooth connection request
3. **Battery Protection:** Monitor 12V line via ADC, shutdown if voltage drops below 11V (indicates engine off)

## Programming Options

1. **USB Programming:** Via built-in CP2102/CP2104 USB-to-Serial
2. **OTA Updates:** Implement Over-The-Air updates via Wi-Fi (after initial USB setup)

## Additional Notes

- **No battery needed** - OBD2 power is sufficient
- **Power management is critical** - implement deep sleep to prevent battery drain
- **CAN termination:** May need 120Ω resistor across CAN High/Low (check vehicle requirements)
- **Testing:** Test on bench with 12V power supply before installing in vehicle
- **Pin Conflict Resolved:** SD card CS moved from GPIO 5 to GPIO 2 to avoid conflict with CAN TX

## Recommended Order of Assembly

1. Test ESP32 board with USB connection
2. Test voltage regulator with 12V input (bench test)
3. Test CAN transceiver communication
4. Test SD card module
5. Assemble on perfboard/protoboard
6. Test complete system on bench
7. Design and print enclosure
8. Final assembly and vehicle testing

