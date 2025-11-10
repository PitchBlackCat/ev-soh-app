# EV Battery State of Health Testing Device

## Project Scope

**Goal:** Create a device that plugs into an EV's OBD2 port to estimate battery State of Health (SOH) without requiring full 24-hour charge/discharge cycles.

## Feasibility Assessment

### Key Challenge
Traditional battery SOH testing requires a full charge/discharge cycle (24+ hours), which is impractical. We need to estimate SOH using available OBD2/CAN bus data.

### Research Findings

**Standard OBD2 Limitations:**
- Standard OBD2 PIDs focus on engine/emissions diagnostics (not applicable to EVs)
- Limited battery data available through standard PIDs
- Most EV battery data is manufacturer-specific (not standardized)
- EV traction batteries (high-voltage) are different from 12V accessory batteries

**EV Battery Data Availability:**
- **Manufacturer-Specific PIDs:** Most EV manufacturers use proprietary CAN bus messages for battery data
- **Battery Management System (BMS):** EVs have BMS that monitors battery health, but access varies by manufacturer
- **Data Access:** May require manufacturer-specific diagnostic protocols beyond standard OBD2
- **Vehicle Compatibility:** Varies significantly by make/model

**Potential Parameters for SOH Estimation:**
1. **State of Charge (SOC)** - Available on most EVs via manufacturer-specific PIDs
2. **Battery Voltage** - Pack voltage and individual cell voltages (if accessible)
3. **Battery Current** - Charge/discharge current
4. **Battery Temperature** - Pack and cell temperatures
5. **Capacity History** - Historical capacity data (if logged by BMS)
6. **Internal Resistance** - May be calculated from voltage/current during load changes
7. **Charge/Discharge Efficiency** - Energy in vs. energy out
8. **Voltage Curve Analysis** - Voltage behavior during partial cycles
9. **Cell Voltage Balance** - Variation between individual cell voltages
10. **Charge/Discharge Rate** - C-rate during operation

**Feasibility Conclusion:**
- **Partially Feasible** - Depends heavily on vehicle manufacturer and model
- **Tesla:** Limited OBD2 access, may require proprietary protocols or direct CAN bus access
- **Nissan Leaf:** Some battery data accessible via OBD2/CAN bus (known to have accessible battery data)
- **Chevy Bolt:** Battery data available through manufacturer-specific PIDs
- **Other EVs:** Varies significantly by manufacturer

**Recommended Approach:**
1. Start with vehicles that have known OBD2 battery data access (Nissan Leaf, Chevy Bolt, some Hyundai/Kia models)
2. Use manufacturer-specific CAN bus messages (not just standard OBD2)
3. Implement multiple estimation methods:
   - Capacity fade estimation from historical data
   - Internal resistance calculation from voltage/current during load changes
   - Voltage curve analysis during partial cycles
   - Temperature-based degradation models
   - Cell balance analysis
4. Combine multiple indicators for more accurate SOH estimation
5. Collect data over time to improve accuracy

## SOH Estimation Methods

### Method 1: Capacity Fade Analysis
- Track actual energy delivered vs. expected energy based on SOC changes
- Compare to original/new battery capacity
- Requires historical data collection over multiple charge cycles

### Method 2: Internal Resistance Estimation
- Calculate resistance from voltage drop during current changes
- Higher resistance indicates degradation
- Formula: R = ΔV / ΔI during load changes

### Method 3: Voltage Curve Analysis
- Analyze voltage behavior during charge/discharge
- Degraded batteries show different voltage curves
- Compare to known good battery curves

### Method 4: Temperature-Based Degradation
- Monitor battery temperature during operation
- Degraded batteries may show abnormal temperature patterns
- Combine with other indicators

### Method 5: Cell Balance Analysis
- Monitor individual cell voltages (if accessible)
- Poor cell balance indicates degradation
- Calculate standard deviation of cell voltages

### Method 6: Charge/Discharge Efficiency
- Track energy in vs. energy out
- Degraded batteries have lower efficiency
- Requires accurate current and voltage measurements

## Implementation Strategy

### Phase 1: Research and Data Collection
- Research specific CAN bus messages for target EV models
- Identify accessible battery parameters per vehicle
- Document manufacturer-specific protocols

### Phase 2: Hardware Development
- ESP32-based device (same hardware as original plan)
- CAN bus interface for manufacturer-specific messages
- Data logging to SD card
- Bluetooth for mobile app communication

### Phase 3: Firmware Development
- CAN bus message parsing for EV battery data
- Data collection and storage
- SOH calculation algorithms
- Multiple estimation method implementation

### Phase 4: Algorithm Development
- Implement multiple SOH estimation methods
- Combine methods for improved accuracy
- Machine learning potential for pattern recognition
- Calibration for different EV models

### Phase 5: Testing and Validation
- Test with known good batteries
- Test with degraded batteries (if available)
- Compare results to full cycle tests
- Refine algorithms based on results

## Technical Considerations

### CAN Bus Access
- May need to access multiple CAN buses (not just OBD2)
- Some EVs have separate CAN buses for battery/BMS
- May require direct CAN bus connection (not just OBD2 port)

### Data Collection Requirements
- Need to collect data over time (days/weeks) for accuracy
- Real-time data collection during driving/charging
- Historical data storage and analysis

### Accuracy Limitations
- Without full cycle, accuracy will be lower than traditional methods
- Multiple methods combined can improve accuracy
- Calibration per vehicle model may be needed

### Vehicle Compatibility
- Start with well-documented vehicles (Nissan Leaf, Chevy Bolt)
- Expand to other models as protocols are reverse-engineered
- May require different firmware/configurations per vehicle

## Next Steps

1. **Research specific EV models** - Identify which vehicles have accessible battery data
2. **Reverse engineer CAN protocols** - Document manufacturer-specific messages
3. **Prototype data collection** - Test with actual EV to see what data is available
4. **Develop SOH algorithms** - Implement estimation methods
5. **Validate accuracy** - Compare to known battery conditions

## Tasks

- [ ] Research which EV models have accessible battery data via OBD2/CAN bus (Nissan Leaf, Chevy Bolt, Tesla, etc.)
- [ ] Research manufacturer-specific CAN bus protocols for battery data access
- [ ] Identify which battery parameters are accessible and useful for SOH estimation
- [ ] Design SOH estimation algorithms using available parameters (capacity fade, internal resistance, voltage curves, etc.)
- [ ] Update device specifications and BOM if needed for EV battery testing (may need additional CAN bus access)

