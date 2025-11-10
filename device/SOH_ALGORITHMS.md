# Battery State of Health (SOH) Estimation Algorithms

## Overview

This document details algorithms for estimating battery State of Health (SOH) using available OBD2/CAN bus parameters, without requiring full 24-hour charge/discharge cycles.

## Algorithm Design Principles

### Key Constraints
- **No Full Cycles:** Cannot perform complete charge/discharge cycles
- **Partial Data:** Limited to available OBD2/CAN bus parameters
- **Real-World Usage:** Must work with normal driving/charging patterns
- **Accuracy vs. Speed:** Balance between accuracy and time required

### Algorithm Requirements
- **Multiple Methods:** Combine several estimation methods for accuracy
- **Historical Data:** Collect data over time for improved accuracy
- **Calibration:** May need vehicle-specific calibration
- **Validation:** Compare to known battery conditions when possible

## Method 1: Capacity Fade Analysis

### Principle
Track actual energy delivered compared to expected energy based on SOC changes, comparing to original/new battery capacity.

### Algorithm

```
1. Collect data during charge/discharge cycles:
   - SOC_start, SOC_end
   - Voltage (V) over time
   - Current (I) over time
   - Temperature (T) over time

2. Calculate energy transferred:
   Energy = ∫(V × I) dt
   
3. Calculate expected energy from SOC change:
   Expected_Energy = (SOC_end - SOC_start) × Nominal_Capacity × Nominal_Voltage
   
4. Calculate actual capacity:
   Actual_Capacity = Energy / (SOC_end - SOC_start)
   
5. Calculate SOH:
   SOH = (Actual_Capacity / Original_Capacity) × 100%
```

### Implementation Details

**Data Collection:**
- Minimum cycle: 20% SOC change
- Multiple cycles for averaging
- Temperature correction: Capacity decreases at low temperatures

**Temperature Correction:**
```
Corrected_Capacity = Measured_Capacity × Temperature_Factor(T)
Temperature_Factor(T) = 1.0 + α × (T - T_ref)
where α ≈ 0.01/°C, T_ref = 25°C
```

**Accuracy:**
- **Single Cycle:** ±5-10% accuracy
- **Multiple Cycles (10+):** ±2-5% accuracy
- **Time Required:** Days to weeks of data collection

### Advantages
- Direct capacity measurement
- Works with partial cycles
- Relatively simple implementation

### Disadvantages
- Requires multiple cycles for accuracy
- Sensitive to measurement errors
- Temperature corrections needed

## Method 2: Internal Resistance Estimation

### Principle
Calculate internal resistance from voltage drop during current changes. Higher resistance indicates degradation.

### Algorithm

```
1. Identify load change events:
   - Acceleration (discharge current increase)
   - Regeneration (charge current increase)
   - Sudden current changes (ΔI > threshold)

2. For each load change:
   - Measure voltage before: V1
   - Measure voltage after: V2
   - Measure current before: I1
   - Measure current after: I2
   
3. Calculate resistance:
   R = (V1 - V2) / (I2 - I1)
   
4. Average resistance over multiple events:
   R_avg = mean(R_values)
   
5. Calculate SOH from resistance:
   SOH = (R_new / R_current) × 100%
   or
   SOH = 100% - (R_current - R_new) / (R_end_of_life - R_new) × 100%
```

### Implementation Details

**Data Collection:**
- High-frequency sampling: 10-100 Hz
- Capture voltage/current during load changes
- Filter out noise and transients

**Resistance Calculation:**
- Use multiple load change events
- Average or median filtering
- Exclude outliers

**Baseline Resistance:**
- Need reference resistance for new battery
- Or use manufacturer specifications
- Typical: 10-50 mΩ for EV battery packs

**SOH Estimation:**
```
If R_new and R_eol (end of life) known:
  SOH = 100% × (R_eol - R_current) / (R_eol - R_new)

Typical resistance increase: 50-100% over battery life
```

### Advantages
- Fast estimation (minutes to hours)
- Works with normal driving
- Strong correlation with degradation

### Disadvantages
- Requires high-frequency sampling
- Sensitive to temperature
- Needs baseline resistance value

## Method 3: Voltage Curve Analysis

### Principle
Analyze voltage behavior during charge/discharge. Degraded batteries show different voltage curves compared to new batteries.

### Algorithm

```
1. Collect voltage data during charge/discharge:
   - Voltage (V) vs SOC
   - Current (I) for C-rate correction
   - Temperature (T) for correction

2. Normalize voltage curve:
   - Map voltage to SOC (0-100%)
   - Correct for C-rate and temperature
   
3. Extract curve features:
   - Voltage at specific SOC points (e.g., 20%, 50%, 80%)
   - Curve slope at different regions
   - Voltage plateau characteristics
   - Curve smoothness/irregularities
   
4. Compare to reference curve:
   - Use known good battery curve as reference
   - Calculate deviation metrics
   - Identify degradation patterns
   
5. Estimate SOH from curve deviation:
   SOH = f(curve_features, reference_features)
```

### Implementation Details

**Feature Extraction:**
- Voltage at key SOC points: V@20%, V@50%, V@80%
- Average voltage: V_avg = mean(V)
- Voltage range: V_range = max(V) - min(V)
- Curve slope: dV/dSOC

**Degradation Indicators:**
- Lower voltage at same SOC
- Reduced voltage range
- Changed curve shape
- Increased curve irregularity

**Machine Learning Potential:**
- Train model on voltage curves vs. SOH
- Use neural networks or regression
- Requires training data

### Advantages
- Works with partial cycles
- Can identify specific degradation modes
- Potential for high accuracy with ML

### Disadvantages
- Requires reference curves
- Complex implementation
- May need machine learning

## Method 4: Cell Balance Analysis

### Principle
Monitor individual cell voltages. Poor cell balance indicates degradation, especially weak/failing cells.

### Algorithm

```
1. Collect individual cell voltages:
   - V_cell[i] for each cell i
   - Multiple measurements over time
   
2. Calculate balance metrics:
   - Mean cell voltage: V_mean = mean(V_cell)
   - Standard deviation: σ = std(V_cell)
   - Maximum deviation: ΔV_max = max(V_cell) - min(V_cell)
   - Cell voltage range: V_range = max(V_cell) - min(V_cell)
   
3. Identify weak cells:
   - Cells with voltage significantly below mean
   - Cells with high voltage variation
   - Cells approaching voltage limits
   
4. Calculate balance-based SOH:
   SOH_balance = 100% - (σ / V_mean) × K
   where K is calibration factor
   
5. Combine with other methods:
   SOH = weighted_average(SOH_methods)
```

### Implementation Details

**Balance Metrics:**
- Good balance: σ < 10 mV
- Moderate imbalance: 10-50 mV
- Poor balance: > 50 mV (indicates problems)

**Weak Cell Detection:**
- Identify cells consistently below mean
- Track cell voltage trends over time
- Flag cells approaching failure

**SOH Estimation:**
```
If σ_new and σ_eol known:
  SOH = 100% × (σ_eol - σ_current) / (σ_eol - σ_new)
```

### Advantages
- Identifies specific problem cells
- Early warning of cell failure
- Works with normal operation

### Disadvantages
- Requires individual cell voltage data
- Not all vehicles provide this
- May not directly indicate overall SOH

## Method 5: Charge/Discharge Efficiency

### Principle
Track energy in vs. energy out. Degraded batteries have lower efficiency.

### Algorithm

```
1. During charge cycle:
   - Measure energy in: E_in = ∫(V × I) dt (where I > 0)
   - Measure SOC change: ΔSOC_charge
   
2. During discharge cycle:
   - Measure energy out: E_out = ∫(V × I) dt (where I < 0)
   - Measure SOC change: ΔSOC_discharge
   
3. Calculate efficiency:
   Efficiency = E_out / E_in × 100%
   
4. Calculate SOH from efficiency:
   SOH = (Efficiency_current / Efficiency_new) × 100%
   
   Typical new battery efficiency: 90-95%
   Degraded battery efficiency: 85-90%
```

### Implementation Details

**Energy Calculation:**
- Integrate power over time
- Account for charging losses
- Temperature corrections

**Efficiency Tracking:**
- Track over multiple cycles
- Average for accuracy
- Exclude extreme conditions

**SOH Estimation:**
```
If Efficiency_new and Efficiency_eol known:
  SOH = 100% × (Efficiency_current - Efficiency_eol) / 
              (Efficiency_new - Efficiency_eol)
```

### Advantages
- Direct efficiency measurement
- Works with partial cycles
- Relatively simple

### Disadvantages
- Requires complete charge/discharge cycles
- Sensitive to measurement errors
- May take time to collect data

## Method 6: Combined Multi-Method Approach

### Principle
Combine multiple estimation methods for improved accuracy and reliability.

### Algorithm

```
1. Calculate SOH using each method:
   - SOH_capacity = Method 1 result
   - SOH_resistance = Method 2 result
   - SOH_voltage = Method 3 result
   - SOH_balance = Method 4 result
   - SOH_efficiency = Method 5 result

2. Weight each method based on:
   - Data availability
   - Method reliability
   - Historical accuracy
   
3. Calculate weighted average:
   SOH = Σ(w_i × SOH_i) / Σ(w_i)
   
   where w_i are weights for each method

4. Calculate confidence interval:
   Confidence = f(data_quality, method_agreement, historical_accuracy)
```

### Implementation Details

**Weight Assignment:**
- Capacity method: w = 0.3 (if sufficient data)
- Resistance method: w = 0.3 (if baseline available)
- Voltage curve: w = 0.2 (if reference available)
- Cell balance: w = 0.1 (if cell data available)
- Efficiency: w = 0.1 (if cycle data available)

**Confidence Calculation:**
- High confidence: Methods agree, good data quality
- Medium confidence: Some agreement, moderate data
- Low confidence: Methods disagree, poor data

**Adaptive Weights:**
- Adjust weights based on data availability
- Increase weight for methods with better data
- Decrease weight for unreliable methods

### Advantages
- Improved accuracy
- More reliable estimates
- Works with limited data

### Disadvantages
- More complex implementation
- Requires calibration
- May need historical data

## Implementation Strategy

### Phase 1: Basic Implementation
1. Implement Method 1 (Capacity Fade)
2. Collect data over multiple cycles
3. Basic SOH estimation

### Phase 2: Enhanced Implementation
1. Add Method 2 (Internal Resistance)
2. Add Method 4 (Cell Balance) if data available
3. Combine methods with simple averaging

### Phase 3: Advanced Implementation
1. Add Method 3 (Voltage Curve)
2. Add Method 5 (Efficiency)
3. Implement weighted combination
4. Add confidence intervals

## Calibration Requirements

### Vehicle-Specific Calibration
- Original battery capacity
- Baseline internal resistance
- Reference voltage curves
- Typical efficiency values

### Data Sources
- Manufacturer specifications
- Initial measurements (if new battery)
- Community data (if available)
- Historical tracking

## Validation and Testing

### Test Cases
1. Known good battery (new or recently tested)
2. Known degraded battery (if available)
3. Multiple vehicles of same model
4. Long-term tracking (months/years)

### Accuracy Targets
- **Initial Estimate:** ±10% accuracy
- **After Calibration:** ±5% accuracy
- **With Historical Data:** ±2-3% accuracy

## Next Steps

1. **Implement Basic Methods:** Start with capacity fade and resistance
2. **Collect Test Data:** Test with actual vehicles
3. **Validate Accuracy:** Compare to known battery conditions
4. **Refine Algorithms:** Improve based on validation results
5. **Add Advanced Methods:** Implement voltage curve and efficiency methods
6. **Combine Methods:** Implement weighted combination approach

