# Battery State of Health (SOH) Estimation Parameters

## Overview

This document identifies which battery parameters are accessible via OBD2/CAN bus and their usefulness for estimating battery State of Health (SOH) without requiring full charge/discharge cycles.

## SOH Definition

**State of Health (SOH)** is typically defined as:
- **Capacity-Based SOH:** Current capacity / Original capacity × 100%
- **Energy-Based SOH:** Current energy capacity / Original energy capacity × 100%
- **General Range:** 100% (new) to 0% (end of life, typically 70-80% for replacement)

## Accessible Parameters via OBD2/CAN Bus

### 1. State of Charge (SOC)

**Availability:** ✅ **High** - Available on most EVs

**Description:**
- Percentage of current charge level (0-100%)
- Calculated by BMS based on voltage, current, and temperature

**Usefulness for SOH:**
- **Direct:** Limited - SOC alone doesn't indicate health
- **Indirect:** ✅ **High** - Essential for capacity calculations
- **Method:** Track SOC changes with energy input/output

**Data Collection:**
- Real-time monitoring during charge/discharge
- Historical tracking over multiple cycles
- Frequency: 1-10 Hz recommended

**SOH Estimation Use:**
- Calculate actual capacity from SOC changes
- Compare to expected capacity
- Track capacity fade over time

### 2. Battery Voltage (Pack Voltage)

**Availability:** ✅ **High** - Available on most EVs

**Description:**
- Total battery pack voltage
- Typically 300-400V for most EVs
- Measured by BMS

**Usefulness for SOH:**
- **Direct:** ⚠️ **Moderate** - Voltage alone limited
- **Indirect:** ✅ **High** - Essential for multiple methods
- **Methods:**
  - Voltage curve analysis
  - Internal resistance calculation
  - Voltage drop during load changes

**Data Collection:**
- Real-time monitoring
- During charge/discharge cycles
- During load changes (acceleration, regen)
- Frequency: 10-100 Hz for accurate analysis

**SOH Estimation Use:**
- Voltage curve shape analysis
- Voltage drop analysis (internal resistance)
- Open circuit voltage (OCV) vs SOC relationship

### 3. Battery Current (Charge/Discharge Current)

**Availability:** ✅ **High** - Available on most EVs

**Description:**
- Current flowing into (charge, positive) or out of (discharge, negative) battery
- Measured by BMS current sensors
- Typically in Amperes (A)

**Usefulness for SOH:**
- **Direct:** ⚠️ **Low** - Current alone doesn't indicate health
- **Indirect:** ✅ **Critical** - Essential for multiple methods
- **Methods:**
  - Internal resistance calculation
  - Capacity calculation (current integration)
  - Charge/discharge efficiency

**Data Collection:**
- Real-time monitoring
- During all operating conditions
- Frequency: 10-100 Hz for accurate integration

**SOH Estimation Use:**
- Calculate internal resistance: R = ΔV / ΔI
- Integrate current for capacity: Q = ∫I dt
- Calculate energy: E = ∫V × I dt

### 4. Battery Temperature

**Availability:** ✅ **High** - Available on most EVs

**Description:**
- Battery pack temperature
- May include individual cell/module temperatures
- Measured by BMS temperature sensors
- Typically in Celsius

**Usefulness for SOH:**
- **Direct:** ⚠️ **Low** - Temperature alone doesn't indicate health
- **Indirect:** ✅ **Moderate** - Important for corrections
- **Methods:**
  - Temperature-based degradation models
  - Performance correction factors
  - Thermal behavior analysis

**Data Collection:**
- Real-time monitoring
- During charge/discharge
- Frequency: 1-10 Hz sufficient

**SOH Estimation Use:**
- Correct capacity/voltage for temperature
- Identify abnormal thermal behavior
- Track temperature-related degradation

### 5. Individual Cell Voltages

**Availability:** ⚠️ **Variable** - Depends on vehicle

**Description:**
- Voltage of individual battery cells
- Measured by BMS cell monitoring circuits
- Typically 3.0-4.2V per cell (Li-ion)

**Usefulness for SOH:**
- **Direct:** ✅ **High** - Cell balance indicates health
- **Indirect:** ✅ **High** - Essential for detailed analysis
- **Methods:**
  - Cell balance analysis
  - Weak cell identification
  - Voltage distribution analysis

**Data Collection:**
- Real-time monitoring
- During charge/discharge
- Frequency: 1-10 Hz sufficient

**SOH Estimation Use:**
- Calculate cell voltage standard deviation
- Identify weak/failing cells
- Monitor cell balance degradation

### 6. Battery Capacity (Nominal/Actual)

**Availability:** ⚠️ **Variable** - May be calculated or reported

**Description:**
- Total battery capacity in Ah (Ampere-hours) or kWh (kilowatt-hours)
- May be reported by BMS or calculated from data
- Original capacity vs. current capacity

**Usefulness for SOH:**
- **Direct:** ✅ **Critical** - Direct SOH indicator
- **Calculation:** From SOC, current, and time data
- **Method:** Capacity fade analysis

**Data Collection:**
- May be reported directly by BMS
- Or calculated from charge/discharge cycles
- Historical tracking over time

**SOH Estimation Use:**
- Direct SOH calculation: SOH = Current Capacity / Original Capacity
- Track capacity fade over time
- Compare to manufacturer specifications

### 7. Charge/Discharge Cycles

**Availability:** ⚠️ **Variable** - May be reported or estimated

**Description:**
- Number of complete charge/discharge cycles
- May be reported by BMS
- Or estimated from usage patterns

**Usefulness for SOH:**
- **Direct:** ⚠️ **Moderate** - Cycle count correlates with degradation
- **Indirect:** ✅ **Moderate** - Useful for degradation models
- **Method:** Cycle-based degradation models

**Data Collection:**
- May be reported by BMS
- Or calculated from charge/discharge events
- Historical tracking

**SOH Estimation Use:**
- Estimate degradation based on cycle count
- Combine with other parameters for accuracy
- Typical degradation: 0.1-0.2% per cycle

### 8. Internal Resistance

**Availability:** ❌ **Not Directly Available** - Must be calculated

**Description:**
- Electrical resistance of battery pack
- Increases with degradation
- Measured indirectly from voltage/current

**Usefulness for SOH:**
- **Direct:** ✅ **High** - Strong indicator of health
- **Calculation:** R = ΔV / ΔI during load changes
- **Method:** Internal resistance estimation

**Data Collection:**
- Calculate from voltage and current data
- During load changes (acceleration, regen)
- Requires high-frequency sampling

**SOH Estimation Use:**
- Higher resistance indicates degradation
- Track resistance increase over time
- Compare to baseline/new battery resistance

### 9. Charge/Discharge Efficiency

**Availability:** ❌ **Not Directly Available** - Must be calculated

**Description:**
- Ratio of energy out to energy in
- Degraded batteries have lower efficiency
- Typically 90-95% for new batteries

**Usefulness for SOH:**
- **Direct:** ✅ **Moderate** - Efficiency decreases with degradation
- **Calculation:** Efficiency = Energy Out / Energy In
- **Method:** Efficiency-based degradation

**Data Collection:**
- Calculate from voltage, current, and time
- During complete charge/discharge cycles
- Requires accurate energy measurements

**SOH Estimation Use:**
- Track efficiency decrease over time
- Lower efficiency indicates degradation
- Combine with other methods

### 10. Voltage Curve Characteristics

**Availability:** ✅ **High** - Derived from voltage data

**Description:**
- Shape of voltage curve during charge/discharge
- Degraded batteries show different curve shapes
- Analysis of voltage behavior

**Usefulness for SOH:**
- **Direct:** ✅ **Moderate** - Curve shape indicates health
- **Analysis:** Compare to known good battery curves
- **Method:** Voltage curve analysis

**Data Collection:**
- Monitor voltage during charge/discharge
- High-frequency sampling (10-100 Hz)
- Multiple cycles for pattern recognition

**SOH Estimation Use:**
- Compare curve shape to reference
- Identify degradation patterns
- Machine learning potential

## Parameter Priority for SOH Estimation

### Critical Parameters (Must Have)
1. **State of Charge (SOC)** - Essential for capacity calculations
2. **Battery Voltage** - Required for multiple methods
3. **Battery Current** - Required for capacity and resistance calculations

### Important Parameters (Highly Useful)
4. **Battery Temperature** - Important for corrections
5. **Individual Cell Voltages** - Excellent for detailed analysis
6. **Battery Capacity** - Direct SOH indicator if available

### Useful Parameters (Enhance Accuracy)
7. **Charge/Discharge Cycles** - Useful for degradation models
8. **Internal Resistance** - Strong health indicator (calculated)
9. **Charge/Discharge Efficiency** - Additional health indicator (calculated)
10. **Voltage Curve Characteristics** - Pattern analysis (derived)

## Data Collection Requirements

### Minimum Data Set
- SOC, Voltage, Current, Temperature
- Real-time collection during operation
- Historical data over multiple cycles

### Optimal Data Set
- All above parameters
- Individual cell voltages
- High-frequency sampling (10-100 Hz)
- Long-term historical data (weeks/months)

### Data Collection Frequency

| Parameter | Minimum Frequency | Optimal Frequency | Notes |
|-----------|------------------|-------------------|-------|
| SOC | 1 Hz | 10 Hz | Changes slowly |
| Voltage | 10 Hz | 100 Hz | For resistance calculation |
| Current | 10 Hz | 100 Hz | For integration accuracy |
| Temperature | 1 Hz | 10 Hz | Changes slowly |
| Cell Voltages | 1 Hz | 10 Hz | If available |

## Parameter Combinations for SOH Methods

### Method 1: Capacity Fade Analysis
**Required Parameters:**
- SOC (start and end)
- Current (integrated over time)
- Voltage (for energy calculation)
- Temperature (for correction)

### Method 2: Internal Resistance Estimation
**Required Parameters:**
- Voltage (during load changes)
- Current (during load changes)
- High-frequency sampling (10-100 Hz)

### Method 3: Voltage Curve Analysis
**Required Parameters:**
- Voltage (during charge/discharge)
- SOC (for curve mapping)
- Current (for C-rate)
- Multiple cycles for pattern recognition

### Method 4: Cell Balance Analysis
**Required Parameters:**
- Individual cell voltages
- Statistical analysis (mean, std dev)
- Historical tracking

### Method 5: Efficiency Analysis
**Required Parameters:**
- Voltage, Current, Time (for energy calculation)
- Complete charge/discharge cycles
- Historical comparison

## Implementation Recommendations

### Phase 1: Basic Implementation
- Collect: SOC, Voltage, Current, Temperature
- Implement: Capacity fade analysis
- Target: Basic SOH estimation

### Phase 2: Enhanced Implementation
- Add: Individual cell voltages (if available)
- Implement: Cell balance analysis
- Add: Internal resistance calculation
- Target: Improved accuracy

### Phase 3: Advanced Implementation
- Add: Voltage curve analysis
- Add: Efficiency analysis
- Implement: Multi-method combination
- Target: High accuracy SOH estimation

## Next Steps

1. **Verify Parameter Availability:** Test with target vehicles to confirm accessible parameters
2. **Implement Data Collection:** Build firmware to collect required parameters
3. **Develop Algorithms:** Implement SOH estimation methods using available parameters
4. **Validate Accuracy:** Compare results to known battery conditions
5. **Refine Methods:** Improve algorithms based on validation results

