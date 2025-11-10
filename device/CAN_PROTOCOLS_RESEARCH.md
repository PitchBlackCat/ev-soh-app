# CAN Bus Protocols for EV Battery Data Access

## Overview

This document details manufacturer-specific CAN bus protocols and methods for accessing EV battery data through OBD2 and direct CAN bus connections.

## Standard OBD2 Limitations

### Standard PIDs
- **Focus:** Engine/emissions diagnostics (not applicable to EVs)
- **Battery Data:** Very limited, primarily 12V accessory battery
- **EV Traction Battery:** Not covered by standard OBD2 PIDs

### ISO 15765-4 (CAN-based OBD2)
- **Protocol:** Standard CAN-based OBD2 protocol
- **Limitation:** Doesn't include EV battery parameters
- **Use:** Basic vehicle communication, but not for battery data

## Manufacturer-Specific Protocols

### Nissan Leaf Protocol

**Access Method:** OBD2 port via ELM327 adapter

**CAN Bus Details:**
- **Primary CAN Bus:** High-speed CAN (500 kbps)
- **Battery Data Location:** Battery Energy Control Module (BECM)
- **Protocol:** Nissan proprietary CAN messages

**Known PIDs/Messages:**
- **SOC (State of Charge):** Available via manufacturer-specific PID
- **SOH (State of Health):** 12-bar gauge data accessible
- **Battery Capacity:** Available in Ah
- **Cell Voltages:** Individual cell voltage data
- **Battery Temperature:** Pack and cell temperatures
- **Current:** Charge/discharge current

**Reverse Engineering Status:**
- ✅ **Well Documented** - Leaf Spy app has reverse-engineered many PIDs
- **Reference:** Leaf Spy Pro app and community documentation
- **CAN IDs:** Documented in Leaf Spy community forums

**Implementation Notes:**
- ELM327 adapter can access most battery data
- Some advanced data may require direct CAN bus access
- Multiple CAN buses may need to be monitored

### Chevy Bolt Protocol

**Access Method:** OBD2 port with GM diagnostic protocols

**CAN Bus Details:**
- **Protocol:** GM UDS (Unified Diagnostic Services)
- **Battery Data Location:** Battery Energy Control Module (BECM)
- **CAN Speed:** 500 kbps (high-speed CAN)

**Known PIDs/Messages:**
- **SOC:** Available via GM-specific PIDs
- **Battery Voltage:** Pack voltage accessible
- **Battery Current:** Charge/discharge current
- **Battery Temperature:** Pack temperature
- **Cell Voltages:** May be accessible (varies by model year)

**Reverse Engineering Status:**
- ⚠️ **Moderately Documented** - Some PIDs known, less than Leaf
- **Reference:** GM diagnostic tool documentation, community forums

**Implementation Notes:**
- Requires UDS protocol support
- May need enhanced OBD2 adapter (not basic ELM327)
- Some data may require GM Tech2 or similar tools

### Tesla Protocol

**Access Method:** Limited OBD2, primarily direct CAN bus

**CAN Bus Details:**
- **Multiple CAN Buses:** Body CAN, Powertrain CAN, Chassis CAN
- **Battery Data Location:** Battery Management System (BMS) on Powertrain CAN
- **Protocol:** Tesla proprietary protocol

**Known PIDs/Messages:**
- **SOC:** Available via proprietary messages
- **Battery Voltage:** Pack voltage accessible
- **Battery Current:** Charge/discharge current
- **Battery Temperature:** Pack and cell temperatures
- **Cell Voltages:** Individual cell data (if accessible)

**Reverse Engineering Status:**
- ⚠️ **Partially Documented** - Scan My Tesla has reverse-engineered some messages
- **Reference:** Scan My Tesla app, TeslaCAN project
- **Challenge:** Requires direct CAN bus access, not just OBD2

**Implementation Notes:**
- **OBD2 Port:** Limited access, may not provide battery data
- **Direct CAN Access:** Required for comprehensive data
- **Hardware:** May need additional CAN bus adapter
- **Complexity:** Most challenging to implement

### Hyundai/Kia Protocol

**Access Method:** OBD2 port with Hyundai/Kia diagnostic protocols

**CAN Bus Details:**
- **Protocol:** Hyundai/Kia proprietary UDS variant
- **Battery Data Location:** Battery Management System (BMS)
- **CAN Speed:** 500 kbps

**Known PIDs/Messages:**
- **SOC:** Available via manufacturer PIDs
- **Battery Voltage:** Pack voltage accessible
- **Battery Current:** Charge/discharge current
- **Battery Temperature:** Pack temperature
- **SOH:** Some models display via factory scan tools

**Reverse Engineering Status:**
- ⚠️ **Limited Documentation** - Some community efforts
- **Reference:** Hyundai/Kia diagnostic tool documentation

**Implementation Notes:**
- Requires UDS protocol support
- May need manufacturer-specific diagnostic tools for full access
- Varies significantly by model year

## CAN Bus Architecture in EVs

### Multiple CAN Buses

Most EVs have multiple CAN buses:

1. **Body CAN Bus**
   - Vehicle body systems
   - Climate control, doors, windows
   - Usually lower speed (125 kbps)

2. **Powertrain CAN Bus**
   - Motor control
   - Battery Management System (BMS)
   - High-speed (500 kbps)
   - **Primary source for battery data**

3. **Chassis CAN Bus**
   - Brakes, steering, suspension
   - Safety systems
   - High-speed (500 kbps)

4. **Infotainment CAN Bus**
   - Entertainment systems
   - Display data
   - May have some battery display data

### OBD2 Port Access

**Standard OBD2 Port:**
- Typically connected to Body CAN or gateway
- May have limited access to Powertrain CAN
- Gateway may filter/translate messages

**Direct CAN Access:**
- Requires physical connection to specific CAN bus
- Bypasses OBD2 gateway limitations
- More comprehensive data access
- **May require additional hardware**

## Implementation Strategy

### Phase 1: OBD2 Port Access
1. Start with OBD2 port (standard connection)
2. Test what data is accessible
3. Use ELM327 or similar adapter
4. Document accessible PIDs/messages

### Phase 2: Enhanced OBD2 Access
1. Use enhanced OBD2 adapters (support UDS, etc.)
2. Access manufacturer-specific PIDs
3. Test with target vehicles (Leaf, Bolt)

### Phase 3: Direct CAN Bus Access (if needed)
1. Identify which CAN bus has battery data
2. Add direct CAN bus connection hardware
3. Monitor multiple CAN buses simultaneously
4. Parse proprietary message formats

## Hardware Requirements

### Basic OBD2 Access
- **ELM327 Adapter:** Basic OBD2 to UART/Bluetooth
- **Limitation:** May not support all manufacturer protocols
- **Cost:** $10-30

### Enhanced OBD2 Access
- **Enhanced ELM327:** Supports UDS and extended protocols
- **OBDLink:** Professional-grade OBD2 adapter
- **Cost:** $50-200

### Direct CAN Bus Access
- **CAN Bus Adapter:** Direct connection to vehicle CAN bus
- **Multi-CAN Adapter:** Monitor multiple CAN buses
- **Additional Hardware:** May need CAN bus tap/connector
- **Cost:** $50-300+

## Protocol Implementation

### UDS (Unified Diagnostic Services)
- **Standard:** ISO 14229
- **Use:** Modern vehicle diagnostics
- **Support:** Required for many manufacturer-specific PIDs
- **Implementation:** More complex than basic OBD2

### ISO-TP (ISO 15765-2)
- **Standard:** Transport protocol for CAN
- **Use:** Multi-frame message transmission
- **Support:** Required for extended data requests

### Manufacturer-Specific Protocols
- **Nissan:** Proprietary CAN messages
- **GM:** UDS-based with GM extensions
- **Tesla:** Fully proprietary protocol
- **Challenge:** Requires reverse engineering or documentation

## Message Format Examples

### Standard OBD2 Request
```
CAN ID: 0x7DF (broadcast)
Data: [0x02, 0x10, 0x03, 0x00, 0x00, 0x00, 0x00, 0x00]
- 0x02: Length
- 0x10: Mode (show current data)
- 0x03: PID (fuel system status)
```

### Manufacturer-Specific Request (Example)
```
CAN ID: 0x7E0 (ECU address)
Data: [0x03, 0x22, 0xXX, 0xXX, 0x00, 0x00, 0x00, 0x00]
- 0x03: Length
- 0x22: UDS Read Data By Identifier
- 0xXX, 0xXX: Data identifier (manufacturer-specific)
```

## Data Collection Strategy

### Real-Time Monitoring
- Continuously monitor CAN bus for battery-related messages
- Filter messages by CAN ID
- Parse message data according to protocol
- Store relevant parameters

### Periodic Queries
- Send diagnostic requests at intervals
- Request specific PIDs/messages
- Parse responses
- Less bandwidth-intensive than continuous monitoring

### Hybrid Approach
- Monitor for broadcast messages (real-time)
- Periodically query for specific data
- Combine both methods for comprehensive data

## Security and Safety Considerations

### Read-Only Access
- **Critical:** Device must be read-only
- **No Write Operations:** Never send commands that modify vehicle behavior
- **Safety:** Ensure no interference with vehicle safety systems

### Message Filtering
- Only monitor/request battery-related data
- Ignore safety-critical messages
- Don't interfere with normal vehicle operation

### Error Handling
- Handle communication errors gracefully
- Don't retry failed requests excessively
- Log errors for debugging

## Documentation Resources

### Community Resources
- **Leaf Spy Forums:** Nissan Leaf protocol documentation
- **TeslaCAN Project:** Tesla CAN bus reverse engineering
- **Open Vehicle Initiative:** Open-source EV diagnostic tools
- **EV Communities:** Various forums with protocol information

### Official Resources
- **ISO Standards:** ISO 15765, ISO 14229 (UDS)
- **SAE Standards:** SAE J1979 (OBD2)
- **Manufacturer Documentation:** Limited public availability

## Next Steps

1. **Choose Target Vehicle:** Start with Nissan Leaf (best documented)
2. **Obtain Hardware:** ELM327 adapter or enhanced OBD2 adapter
3. **Test Data Access:** Connect to vehicle and test what's accessible
4. **Document Messages:** Log and document CAN messages
5. **Reverse Engineer:** Identify message formats and data locations
6. **Implement Parser:** Create firmware to parse battery data
7. **Expand to Other Models:** Repeat process for other vehicles

