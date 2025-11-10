# EV Battery SoH Diagnostic Tool

A portable EV battery State of Health (SoH) diagnostic system consisting of an ESP32-based device that plugs into an EV's OBD2 port and a mobile app for taking battery health measurements and making informed decisions.

## Project Overview

This project enables mechanics and car salespeople to:
- **Take battery measurements** - Plug in the device to quickly assess EV battery State of Health (SoH)
- **Make informed decisions** - Mechanics can recommend battery swaps, salespeople can gauge battery value
- **Log measurements** - Store battery health data with license plate identification for record-keeping
- **Track vehicle history** - View historical battery measurements for a vehicle using license plate
- **Cloud storage** - Backup measurements to the cloud for access across devices (requires subscription)
- **Subscription-based access** - Monthly subscription paywall for accessing battery SoH features

The system consists of four main components:
1. **ESP32 Device** - Portable diagnostic tool that plugs into EV's OBD2 port for on-demand measurements
2. **Mobile App** - Connects via Bluetooth to display battery SoH data, manages subscriptions, logs measurements
3. **Backend API** - Cloud service for user accounts, subscription management, payment processing, and data storage
4. **PostgreSQL Database** - Stores user information, subscription/payment data, vehicle information, and battery SoH measurements

## Project Structure

```
car-bat-info/
├── device/          # ESP32 hardware and firmware
│   └── README.md           # Device documentation
│
├── app/            # Mobile application
│   └── README.md           # App documentation
│
├── backend/        # Backend API server
│   └── README.md           # Backend architecture and API documentation
│
├── database/       # Database schema and setup
│   └── README.md           # PostgreSQL database design
│
└── README.md       # This file
```

## Quick Start

### Device Setup
1. Read the [Device README](device/README.md) for complete device documentation
2. Review [`device/BOM.md`](device/BOM.md) to order components
3. Follow [`device/PIN_ASSIGNMENTS.md`](device/PIN_ASSIGNMENTS.md) for hardware assembly
4. Check [`device/IMPLEMENTATION_SUMMARY.md`](device/IMPLEMENTATION_SUMMARY.md) for implementation details
5. Develop firmware using Arduino IDE with ESP32 board package

### App Development
1. Read the [App README](app/README.md) for complete app documentation
2. Choose development platform (React Native, Flutter, or Native)
3. Set up Bluetooth communication with the device
4. Implement subscription management and payment processing

### Backend Setup
1. Read the [Backend README](backend/README.md) for complete backend documentation
2. Read the [Database README](database/README.md) for database schema and setup
3. Set up PostgreSQL database
4. Configure environment variables (including Stripe keys)
5. Start the server

## Key Features

### Device Features
- ✅ Portable diagnostic tool - plug in when needed, no permanent installation
- ✅ OBD2/CAN bus communication for EV battery data access
- ✅ Battery parameter collection (SOC, voltage, current, temperature, cell voltages)
- ✅ Battery State of Health (SoH) estimation using multiple algorithms
- ✅ MicroSD card data logging for measurement records
- ✅ Bluetooth communication with mobile app
- ✅ Quick measurement capability - assess battery health in minutes

### App Features
- ✅ User registration and login (for mechanics and car salespeople)
- ✅ Monthly subscription management and payment processing
- ✅ Paywall enforcement (subscription required for battery SoH features)
- ✅ Bluetooth device connection
- ✅ Real-time battery SoH measurement display
- ✅ Battery health metrics (SOC, voltage, current, temperature, cell balance)
- ✅ Measurement logging with license plate identification
- ✅ Historical battery measurements (tracked by license plate for vehicle history)
- ✅ Decision support - battery swap recommendations, value assessment
- ✅ Data export capabilities (CSV, JSON, PDF reports)
- ✅ Cloud data synchronization (requires active subscription)
- ✅ Offline mode with local storage
- ✅ Battery health summaries and reports

### Backend Features
- ✅ User registration and authentication (JWT)
- ✅ Subscription management (monthly plans)
- ✅ Payment processing integration (Stripe)
- ✅ Device and vehicle management
- ✅ Battery SoH data storage and retrieval (subscription-gated)
- ✅ License plate-based tracking for long-term battery health monitoring
- ✅ Battery health statistics and analytics
- ✅ RESTful API endpoints with subscription access control

## Power Supply

**The device is powered directly from the OBD2 port** - No external battery needed!

- OBD2 Pin 16 provides 12V power (500mA-1A typical)
- Voltage regulator steps down to 3.3V for ESP32
- Portable design - plug in when needed, unplug when done
- No need for power management since device is only used during measurements

## Estimated Costs

- **Device:** $30-70 (depending on build type)
- **App:** Free (open source development)
- **Backend Hosting:** $5-20/month (depending on usage and provider)
- **Database:** Included with backend hosting or $5-15/month standalone
- **Payment Processing:** Stripe fees (typically 2.9% + $0.30 per transaction)
- **Total Hardware:** $30-70 for complete system
- **Subscription:** Monthly subscription fee (set by project owner)

## Documentation

### Main Documentation Files

- **[Device README](device/README.md)** - Complete device documentation, hardware setup, and firmware development guide
- **[App README](app/README.md)** - Mobile app architecture, features, and development guide
- **[Backend README](backend/README.md)** - Backend API architecture, endpoints, subscription management, and setup guide
- **[Database README](database/README.md)** - PostgreSQL database schema design, tables, and setup instructions

### Additional Device Documentation

- [`device/BOM.md`](device/BOM.md) - Complete bill of materials with part numbers
- [`device/PIN_ASSIGNMENTS.md`](device/PIN_ASSIGNMENTS.md) - Verified GPIO pin configuration
- [`device/IMPLEMENTATION_SUMMARY.md`](device/IMPLEMENTATION_SUMMARY.md) - Implementation summary and details
- [`device/EV_MODELS_RESEARCH.md`](device/EV_MODELS_RESEARCH.md) - EV models research and compatibility
- [`device/CAN_PROTOCOLS_RESEARCH.md`](device/CAN_PROTOCOLS_RESEARCH.md) - CAN bus protocols research
- [`device/SOH_PARAMETERS.md`](device/SOH_PARAMETERS.md) - Battery SoH estimation parameters
- [`device/SOH_ALGORITHMS.md`](device/SOH_ALGORITHMS.md) - Battery SoH estimation algorithms
- [`.mdc/context.mdc`](.mdc/context.mdc) - Technical research context and specifications

## Technology Stack

### Device
- **Microcontroller:** ESP32-WROOM-32E
- **Programming:** Arduino IDE
- **Communication:** Bluetooth Classic/BLE
- **Storage:** MicroSD card (SPI)
- **OBD2 Interface:** CAN bus via MCP2551/SN65HVD230
- **Battery Data:** Manufacturer-specific CAN protocols (Nissan Leaf, Chevy Bolt, etc.)

### App
- **Platform:** React Native, Flutter, or Native (iOS/Android)
- **Bluetooth:** Platform-specific BLE libraries
- **Storage:** Local database (SQLite, Realm, etc.)
- **API:** RESTful API client for cloud sync and subscription management
- **Payment:** Stripe SDK for subscription and payment processing

### Backend
- **Runtime:** Node.js
- **Framework:** Express.js
- **Language:** TypeScript
- **Database:** PostgreSQL
- **Authentication:** JWT (JSON Web Tokens)
- **Payment Processing:** Stripe
- **ORM:** Prisma, TypeORM, or Knex.js

## Development Status

- [x] Hardware research and BOM creation
- [x] Pin assignments and component verification
- [x] Backend architecture and API design
- [x] Database schema design
- [ ] Hardware assembly
- [ ] Firmware development
- [ ] App development
- [ ] Backend implementation
- [ ] Database setup and migrations
- [ ] Integration testing
- [ ] Vehicle testing

## Important Notes

### Safety
- Always test on bench with 12V power supply before using in customer vehicles
- Include fuse (1A) and reverse polarity protection
- Ensure proper CAN bus termination if required
- Device must be READ-ONLY - never send commands that modify vehicle behavior
- Test device can be safely plugged/unplugged multiple times

### Compatibility
- Works with EVs that provide battery data via OBD2/CAN bus
- Best compatibility with Nissan Leaf, Chevy Bolt (well-documented protocols)
- Tesla vehicles may require direct CAN bus access (not just OBD2 port)
- License plate identification enables tracking measurements for the same vehicle over time
- Portable design allows testing multiple vehicles with a single device
- See [Device README](device/README.md) for detailed compatibility information

## Contributing

This is a personal project, but suggestions and improvements are welcome!

## License

This project is provided as-is for educational and development purposes.

## Data Flow

The complete data flow through the system:

1. **Mechanic/Salesperson** plugs ESP32 device into EV's OBD2 port
2. **ESP32 Device** collects battery SoH data via OBD2/CAN bus and stores measurement locally on MicroSD card
3. **Mobile App** connects via Bluetooth and receives battery SoH measurement data
4. **Mobile App** requires active subscription to access battery SoH features (paywall)
5. **User** logs measurement with license plate for vehicle identification
6. **Mobile App** stores measurement locally and can work offline
7. **Mobile App** syncs measurement data to **Backend API** when online (requires active subscription)
8. **Backend API** verifies subscription status and stores measurement in **PostgreSQL Database**
9. **User** can retrieve historical battery measurements for a vehicle using license plate (requires active subscription)
10. **User** makes decisions based on battery health - mechanics recommend swaps, salespeople assess value

## Resources

### Hardware & Firmware
- [ESP32 Documentation](https://docs.espressif.com/projects/esp-idf/)
- [Arduino ESP32](https://github.com/espressif/arduino-esp32)
- [OBD2 Protocol](https://en.wikipedia.org/wiki/On-board_diagnostics)

### Backend & Database
- [Express.js Documentation](https://expressjs.com/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Stripe Documentation](https://stripe.com/docs)

### Mobile Development
- [React Native](https://reactnative.dev/)
- [Flutter](https://flutter.dev/)
- Platform-specific Bluetooth documentation

## Support

For questions or issues:
1. Check the main documentation files:
   - [Device README](device/README.md) for hardware and firmware questions
   - [App README](app/README.md) for mobile app development questions
   - [Backend README](backend/README.md) for API and backend questions
   - [Database README](database/README.md) for database schema questions
2. Review the technical context in [`.mdc/context.mdc`](.mdc/context.mdc)
3. Verify pin assignments in [`device/PIN_ASSIGNMENTS.md`](device/PIN_ASSIGNMENTS.md)

---

**Happy building! 🚗📱**
