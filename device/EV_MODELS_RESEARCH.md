# EV Models Battery Data Accessibility Research

## Overview

This document summarizes research on which electric vehicle models have accessible battery data via OBD2/CAN bus for State of Health (SOH) estimation.

## Key Findings

### General Observations

- **Standardization Challenge:** Unlike ICE vehicles, EV battery diagnostics are not standardized across manufacturers
- **Proprietary Protocols:** Most manufacturers use proprietary CAN bus messages and PIDs for battery data
- **Third-Party Tools:** Several apps have reverse-engineered protocols (Leaf Spy, Scan My Tesla)
- **Data Availability:** Varies significantly by manufacturer and model year

## Vehicle-Specific Analysis

### Nissan Leaf

**Battery Data Accessibility:** ✅ **GOOD**

- **Known Tools:** Leaf Spy app successfully accesses detailed battery data
- **Available Data:**
  - State of Charge (SOC)
  - State of Health (SOH) - 12-bar gauge data
  - Battery capacity (Ah)
  - Individual cell voltages
  - Battery temperature
  - Charge/discharge current
  - Historical capacity data
- **Access Method:** OBD2 port with ELM327 adapter
- **Protocol:** Manufacturer-specific PIDs via CAN bus
- **Battery Energy Control Module (BECM):** Accessible via scan tool
- **Notes:** One of the most accessible EVs for battery diagnostics

**Recommendation:** ✅ **Excellent starting point** - Well-documented and accessible

### Chevy Bolt EV

**Battery Data Accessibility:** ✅ **GOOD**

- **Available Data:**
  - State of Charge (SOC)
  - Battery voltage and current
  - Battery temperature
  - Manufacturer-specific PIDs available
- **Access Method:** OBD2 port with enhanced diagnostic tools
- **Protocol:** GM-specific diagnostic protocols
- **Notes:** Battery data accessible through manufacturer-specific PIDs

**Recommendation:** ✅ **Good candidate** - Accessible battery data

### Tesla Models (Model 3, Model Y, Model S, Model X)

**Battery Data Accessibility:** ⚠️ **LIMITED**

- **Known Tools:** Scan My Tesla app (requires additional hardware)
- **Challenges:**
  - Limited OBD2 access (Tesla uses proprietary diagnostic system)
  - May require direct CAN bus access (not just OBD2 port)
  - Proprietary protocols not publicly documented
- **Available Data (if accessible):**
  - State of Charge (SOC)
  - Battery voltage and current
  - Battery temperature
  - Some BMS data
- **Access Method:** 
  - OBD2 port (limited)
  - Direct CAN bus access (more comprehensive)
  - Tesla's diagnostic port (proprietary)
- **Notes:** Most challenging to access, requires specialized hardware/software

**Recommendation:** ⚠️ **Advanced project** - Not recommended for initial development

### Hyundai/Kia EVs (Kona EV, Niro EV, Ioniq EV)

**Battery Data Accessibility:** ✅ **MODERATE**

- **Available Data:**
  - State of Charge (SOC)
  - Battery voltage and current
  - Battery temperature
  - Some models display SOH via factory scan tools
- **Access Method:** OBD2 port with manufacturer-specific protocols
- **Protocol:** Hyundai/Kia proprietary diagnostic protocols
- **Notes:** Some battery data accessible, varies by model year

**Recommendation:** ✅ **Moderate candidate** - Worth investigating

### BMW i3

**Battery Data Accessibility:** ⚠️ **MODERATE**

- **Available Data:**
  - State of Charge (SOC)
  - Battery voltage and current
  - Battery temperature
- **Access Method:** OBD2 port, may require BMW-specific tools
- **Notes:** Limited public documentation on battery data access

**Recommendation:** ⚠️ **Moderate candidate** - Limited documentation

### Ford Mustang Mach-E, F-150 Lightning

**Battery Data Accessibility:** ❓ **UNKNOWN**

- **Limited Information:** Newer models, limited public documentation
- **Access Method:** OBD2 port (standard)
- **Notes:** May have accessible data, but requires research

**Recommendation:** ❓ **Research needed** - Not recommended for initial development

### Volkswagen ID. Series, Audi e-tron

**Battery Data Accessibility:** ⚠️ **MODERATE**

- **Available Data:**
  - State of Charge (SOC)
  - Battery voltage and current
  - Battery temperature
- **Access Method:** OBD2 port with VW/Audi diagnostic protocols
- **Notes:** Some data accessible, may require VCDS or similar tools

**Recommendation:** ⚠️ **Moderate candidate** - Requires specialized knowledge

## Summary Table

| Vehicle Model | Data Accessibility | Recommended for Development | Notes |
|--------------|-------------------|---------------------------|-------|
| Nissan Leaf | ✅ Excellent | ✅ **YES** | Best documented, Leaf Spy app available |
| Chevy Bolt | ✅ Good | ✅ **YES** | Accessible via manufacturer PIDs |
| Hyundai/Kia EVs | ✅ Moderate | ✅ **Maybe** | Some data accessible |
| Tesla Models | ⚠️ Limited | ❌ **NO** | Requires specialized hardware |
| BMW i3 | ⚠️ Moderate | ⚠️ **Maybe** | Limited documentation |
| VW/Audi EVs | ⚠️ Moderate | ⚠️ **Maybe** | Requires specialized tools |
| Ford EVs | ❓ Unknown | ❌ **NO** | Too new, limited info |

## Recommended Development Strategy

### Phase 1: Start with Best Candidates
1. **Nissan Leaf** - Primary target (best documentation)
2. **Chevy Bolt** - Secondary target (good accessibility)

### Phase 2: Expand to Other Models
- After successful implementation on Leaf/Bolt
- Research and reverse-engineer protocols for other models
- Build model-specific firmware/configurations

### Phase 3: Advanced Models
- Tesla (requires significant additional work)
- Other manufacturers as protocols are discovered

## Data Access Methods

### Method 1: Standard OBD2 PIDs
- **Limitation:** Very limited for EV battery data
- **Use:** Basic vehicle info, some generic parameters

### Method 2: Manufacturer-Specific PIDs
- **Requirement:** Reverse-engineered or documented PIDs
- **Examples:** Leaf Spy PIDs, GM-specific PIDs
- **Use:** Access to detailed battery data

### Method 3: Direct CAN Bus Access
- **Requirement:** Access to vehicle's CAN bus (not just OBD2)
- **Use:** Most comprehensive data access
- **Challenge:** May require additional hardware connections

### Method 4: Proprietary Diagnostic Tools
- **Examples:** VCDS (VW/Audi), Tech2 (GM), etc.
- **Use:** Manufacturer-approved access
- **Limitation:** Expensive, may not be suitable for consumer device

## Third-Party Tools Reference

### Leaf Spy (Nissan Leaf)
- **Platform:** iOS, Android
- **Function:** Comprehensive battery diagnostics
- **Data Access:** OBD2 via ELM327 adapter
- **Value:** Excellent reference for accessible PIDs

### Scan My Tesla
- **Platform:** Android
- **Function:** Tesla battery diagnostics
- **Data Access:** Requires additional CAN bus adapter
- **Value:** Reference for Tesla data access methods

## Legal and Ethical Considerations

- **Reverse Engineering:** May be necessary but check legal implications
- **Warranty:** Ensure device doesn't void vehicle warranty
- **Safety:** Must not interfere with vehicle safety systems
- **Data Privacy:** Consider data collection and storage practices

## Next Steps

1. **Obtain Test Vehicles:** Secure access to Nissan Leaf and/or Chevy Bolt
2. **Research Specific PIDs:** Document exact CAN bus messages for target vehicles
3. **Prototype Data Collection:** Test what data is actually accessible
4. **Document Protocols:** Create detailed protocol documentation
5. **Build Model Database:** Expand to other vehicles as protocols are discovered

