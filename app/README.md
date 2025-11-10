# EV Battery SoH Mobile App

This folder will contain the mobile application that connects to the ESP32 device via Bluetooth to take EV battery State of Health (SoH) measurements.

## Overview

The mobile app is the primary interface for mechanics and car salespeople to:
- **Register and login** - User account management for professionals
- **Subscribe** - Monthly subscription paywall to access battery SoH features
- **Connect to device** - Connect to ESP32 device via Bluetooth when plugged into EV
- **Take measurements** - Collect battery SoH data and metrics for a vehicle
- **Log measurements** - Record measurements with license plate identification
- **View history** - Access historical battery measurements for a vehicle by license plate
- **Make decisions** - Mechanics can recommend battery swaps, salespeople can assess battery value
- **Sync to cloud** - Backup measurement data to cloud for access across devices
- **Generate reports** - Create battery health reports for customers or records

## Platform Options

The app can be developed using:

### Option 1: React Native (Cross-platform)
- Single codebase for iOS and Android
- Good Bluetooth support via `react-native-ble-manager`
- Google Maps integration via `react-native-maps`
- Large community and ecosystem

### Option 2: Flutter (Cross-platform)
- Single codebase for iOS and Android
- Bluetooth support via `flutter_blue`
- Google Maps integration via `google_maps_flutter`
- Modern UI framework

### Option 3: Native Development
- **iOS:** Swift with CoreBluetooth
- **Android:** Kotlin/Java with Bluetooth API
- Best performance and platform integration
- Requires separate codebases

## Key Features to Implement

### Authentication & Subscription
- User registration and login
- Email verification
- Password reset functionality
- Subscription management (monthly plans)
- Payment processing integration (Stripe)
- Subscription status checking
- Paywall enforcement (restrict access to battery SoH features without active subscription)

### Bluetooth Communication
- Device discovery and pairing
- Command/response protocol for battery data requests
- Real-time battery SoH data streaming
- Historical data retrieval from device
- Error handling and reconnection logic

### Battery SoH Measurement
- Real-time battery State of Health (SoH) percentage display
- Battery parameters display (SOC, voltage, current, temperature)
- Cell voltage monitoring (min, max, avg, stddev)
- Capacity metrics (remaining, original, fade percentage)
- Internal resistance monitoring
- Charge cycle tracking
- Charge/discharge efficiency metrics
- Quick measurement workflow - connect, measure, log

### Data Visualization
- Real-time battery health measurement display
- Historical measurement charts (by license plate for vehicle history)
- Battery capacity fade visualization
- Cell balance indicators
- Temperature monitoring graphs
- Measurement comparison - compare current vs previous measurements

### Data Management
- Local storage of battery SoH measurements
- License plate-based vehicle identification for measurements
- Measurement logging with timestamp and vehicle info
- Data sync to cloud (requires active subscription)
- Data export (CSV, JSON, PDF reports)
- Data filtering and search by license plate
- Battery health summaries and reports
- Decision support - battery swap recommendations, value assessment

## Communication Protocol

The app will communicate with the ESP32 device using a custom Bluetooth protocol:

### Commands (App → Device)
- `READ_BATTERY_SOH` - Request current battery SoH data
- `READ_BATTERY_PARAMS` - Request battery parameters (SOC, voltage, current, temperature)
- `READ_CELL_VOLTAGES` - Request individual cell voltage data
- `GET_HISTORY` - Request historical battery SoH data from SD card
- `GET_CAPACITY_DATA` - Request capacity and fade metrics
- `GET_RESISTANCE_DATA` - Request internal resistance data

### Responses (Device → App)
- `BATTERY_SOH_RESPONSE <soh>,<method>` - SoH percentage and calculation method
- `BATTERY_PARAMS_RESPONSE <soc>,<voltage>,<current>,<temp>` - Battery parameters
- `CELL_VOLTAGES_RESPONSE <min>,<max>,<avg>,<stddev>` - Cell voltage statistics
- `HISTORY_DATA <data>` - Historical battery data chunk
- `STATUS <status>` - Device status updates

## Data Structure

### Real-time Battery SoH Data
```json
{
  "timestamp": "2024-01-01T12:00:00Z",
  "sohPercentage": 85.5,
  "sohMethod": "combined",
  "socPercentage": 75.0,
  "voltage": 350.5,
  "current": -15.2,
  "temperature": 25.3,
  "cellVoltageMin": 3.65,
  "cellVoltageMax": 3.68,
  "cellVoltageAvg": 3.66,
  "cellVoltageStddev": 0.01,
  "capacityRemainingKwh": 60.5,
  "capacityOriginalKwh": 70.8,
  "capacityFadePercentage": 14.5,
  "internalResistanceMohm": 45.2,
  "chargeCycles": 1250,
  "chargeEfficiency": 95.2,
  "dischargeEfficiency": 94.8
}
```

### Vehicle Information
```json
{
  "id": "uuid",
  "make": "Nissan",
  "model": "Leaf",
  "year": 2020,
  "licensePlate": "ABC-123",
  "batteryCapacityKwh": 70.8,
  "batteryType": "Li-ion"
}
```

### Subscription Status
```json
{
  "status": "active",
  "planType": "monthly",
  "currentPeriodEnd": "2024-02-01T00:00:00Z",
  "hasAccess": true
}
```

## Subscription & Payment Flow

### Subscription Management
- Display current subscription status
- Show subscription expiration date
- Handle subscription renewal
- Cancel subscription (cancels at period end)
- Reactivate canceled subscription
- Payment method management

### Paywall Implementation
- Check subscription status on app launch
- Restrict access to battery SoH features without active subscription
- Show subscription prompt when accessing restricted features
- Allow registration/login without subscription
- Display subscription benefits and pricing

### Payment Integration
- Stripe (or similar) payment processing
- Secure payment method entry
- Payment confirmation and receipts
- Handle payment failures gracefully
- Webhook handling for subscription updates

## Development Setup

### Prerequisites
- Node.js (for React Native) or Flutter SDK
- Android Studio / Xcode for native development
- Google Maps API key
- Bluetooth permissions configuration

### Getting Started
1. Choose development platform
2. Set up project structure
3. Configure Bluetooth permissions
4. Implement device discovery
5. Develop communication protocol
6. Integrate Google Maps
7. Build UI components

## Testing

- Test with ESP32 device in EV
- Verify Bluetooth connection stability
- Test subscription flow and paywall enforcement
- Validate payment processing
- Test data synchronization with cloud
- Validate license plate tracking over time
- Test battery SoH data accuracy
- Performance testing with large historical datasets
- Test offline mode and data sync

## Future Enhancements

- Annual subscription plan option
- Battery health predictions and alerts
- Multi-vehicle support with family plans
- Battery health comparison features
- Advanced analytics and ML-based insights
- Widget support for quick battery stats
- Apple Watch / Wear OS support
- Push notifications for significant SoH changes
- Battery warranty tracking
- Resale value estimation based on battery health

## Resources

- React Native: https://reactnative.dev/
- Flutter: https://flutter.dev/
- Google Maps API: https://developers.google.com/maps
- Bluetooth Low Energy: Platform-specific documentation

