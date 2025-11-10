# EV Battery SoH Backend API

A Node.js, Express, and TypeScript backend service for user registration, authentication, subscription management, payment processing, and cloud data storage for the EV Battery State of Health (SoH) monitoring system.

## Overview

The backend provides cloud storage and synchronization capabilities for EV battery SoH measurements collected by the ESP32 device and mobile app. Mechanics and car salespeople can register accounts, authenticate, subscribe to monthly plans, and sync their battery health measurements to the cloud for record-keeping and analysis. The app is paywalled by monthly subscription, requiring active subscription status to access battery SoH features.

## System Architecture

### Data Flow
```
ESP32 Device → Bluetooth → Mobile App → HTTP/HTTPS → Backend API → PostgreSQL Database
```

### Key Components
1. **User Management** - Registration, authentication, and profile management (for mechanics and car salespeople)
2. **Subscription Management** - Monthly subscription plans, status tracking, and access control
3. **Payment Processing** - Payment handling via Stripe or similar payment processor
4. **Data Synchronization** - Receiving and storing battery SoH measurements from mobile apps
5. **Data Retrieval** - API endpoints for querying historical battery measurements by license plate (requires active subscription)
6. **Device Management** - Associating devices with user accounts
7. **Vehicle Management** - Managing vehicle information for measurements (tracked by license plate)

## Technology Stack

- **Runtime:** Node.js (v18+ recommended)
- **Framework:** Express.js
- **Language:** TypeScript
- **Database:** PostgreSQL (see `../database/README.md`)
- **Authentication:** JWT (JSON Web Tokens)
- **Payment Processing:** Stripe (or similar payment processor)
- **Validation:** Express Validator or Zod
- **ORM/Query Builder:** Prisma, TypeORM, or Knex.js
- **Environment:** dotenv for configuration

## Project Structure

```
backend/
├── src/
│   ├── config/          # Configuration files
│   │   ├── database.ts  # Database connection
│   │   └── env.ts       # Environment variables
│   ├── controllers/     # Request handlers
│   │   ├── auth.controller.ts
│   │   ├── user.controller.ts
│   │   ├── subscription.controller.ts
│   │   ├── payment.controller.ts
│   │   ├── device.controller.ts
│   │   ├── vehicle.controller.ts
│   │   └── battery-soh.controller.ts
│   ├── middleware/      # Express middleware
│   │   ├── auth.middleware.ts
│   │   ├── subscription.middleware.ts  # Check subscription status
│   │   ├── error.middleware.ts
│   │   └── validation.middleware.ts
│   ├── models/          # Data models/types
│   │   ├── user.model.ts
│   │   ├── subscription.model.ts
│   │   ├── payment.model.ts
│   │   ├── device.model.ts
│   │   ├── vehicle.model.ts
│   │   └── battery-soh.model.ts
│   ├── routes/          # API routes
│   │   ├── auth.routes.ts
│   │   ├── user.routes.ts
│   │   ├── subscription.routes.ts
│   │   ├── payment.routes.ts
│   │   ├── device.routes.ts
│   │   ├── vehicle.routes.ts
│   │   └── battery-soh.routes.ts
│   ├── services/        # Business logic
│   │   ├── auth.service.ts
│   │   ├── user.service.ts
│   │   ├── subscription.service.ts
│   │   ├── payment.service.ts
│   │   ├── device.service.ts
│   │   └── battery-soh.service.ts
│   ├── utils/           # Utility functions
│   │   ├── logger.ts
│   │   └── helpers.ts
│   └── app.ts           # Express app setup
│   └── server.ts        # Server entry point
├── tests/               # Test files
├── .env.example         # Environment variables template
├── package.json
├── tsconfig.json
└── README.md
```

## API Endpoints

### Authentication

#### POST `/api/auth/register`
Register a new user account.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123",
  "name": "John Doe"
}
```

**Response:**
```json
{
  "success": true,
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "name": "John Doe",
    "createdAt": "2024-01-01T00:00:00Z"
  },
  "token": "jwt_token_here"
}
```

#### POST `/api/auth/login`
Authenticate user and receive JWT token.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

**Response:**
```json
{
  "success": true,
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "name": "John Doe"
  },
  "token": "jwt_token_here"
}
```

#### POST `/api/auth/refresh`
Refresh JWT token.

**Headers:**
- `Authorization: Bearer <refresh_token>`

### User Management

#### GET `/api/users/me`
Get current user profile.

**Headers:**
- `Authorization: Bearer <jwt_token>`

**Response:**
```json
{
  "success": true,
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "name": "John Doe",
    "emailVerified": true,
    "createdAt": "2024-01-01T00:00:00Z"
  }
}
```

#### PUT `/api/users/me`
Update user profile.

**Headers:**
- `Authorization: Bearer <jwt_token>`

**Request Body:**
```json
{
  "name": "Updated Name",
  "preferences": {
    "units": "metric",
    "timezone": "America/New_York"
  }
}
```

### Subscription Management

#### GET `/api/subscriptions/me`
Get current user's subscription status.

**Headers:**
- `Authorization: Bearer <jwt_token>`

**Response:**
```json
{
  "success": true,
  "subscription": {
    "id": "uuid",
    "status": "active",
    "planType": "monthly",
    "currentPeriodStart": "2024-01-01T00:00:00Z",
    "currentPeriodEnd": "2024-02-01T00:00:00Z",
    "cancelAtPeriodEnd": false
  },
  "hasAccess": true
}
```

#### POST `/api/subscriptions/create`
Create a new subscription (monthly plan).

**Headers:**
- `Authorization: Bearer <jwt_token>`

**Request Body:**
```json
{
  "planType": "monthly",
  "paymentMethodId": "pm_xxxxx"  // Stripe payment method ID
}
```

**Response:**
```json
{
  "success": true,
  "subscription": {
    "id": "uuid",
    "status": "active",
    "planType": "monthly",
    "currentPeriodStart": "2024-01-01T00:00:00Z",
    "currentPeriodEnd": "2024-02-01T00:00:00Z"
  }
}
```

#### POST `/api/subscriptions/cancel`
Cancel subscription (cancels at period end).

**Headers:**
- `Authorization: Bearer <jwt_token>`

**Response:**
```json
{
  "success": true,
  "subscription": {
    "id": "uuid",
    "status": "active",
    "cancelAtPeriodEnd": true,
    "currentPeriodEnd": "2024-02-01T00:00:00Z"
  }
}
```

#### POST `/api/subscriptions/reactivate`
Reactivate a canceled subscription.

**Headers:**
- `Authorization: Bearer <jwt_token>`

### Payment Management

#### GET `/api/payments`
Get payment history for current user.

**Headers:**
- `Authorization: Bearer <jwt_token>`

**Query Parameters:**
- `limit` (optional) - Number of records (default: 50, max: 100)
- `offset` (optional) - Pagination offset

**Response:**
```json
{
  "success": true,
  "payments": [
    {
      "id": "uuid",
      "amount": 9.99,
      "currency": "USD",
      "status": "succeeded",
      "description": "Monthly subscription",
      "createdAt": "2024-01-01T00:00:00Z",
      "receiptUrl": "https://..."
    }
  ],
  "pagination": {
    "total": 10,
    "limit": 50,
    "offset": 0
  }
}
```

#### GET `/api/payments/:paymentId`
Get specific payment details.

**Headers:**
- `Authorization: Bearer <jwt_token>`

#### POST `/api/payments/webhook`
Webhook endpoint for payment processor (Stripe) events.

**Headers:**
- `Stripe-Signature: <signature>` (Stripe webhook signature)

**Note:** This endpoint should verify webhook signatures and handle events like:
- `payment_intent.succeeded`
- `payment_intent.payment_failed`
- `customer.subscription.updated`
- `customer.subscription.deleted`

### Device Management

#### POST `/api/devices`
Register a new ESP32 device.

**Headers:**
- `Authorization: Bearer <jwt_token>`

**Request Body:**
```json
{
  "deviceId": "ESP32_MAC_ADDRESS",
  "name": "My Car OBD2 Device",
  "firmwareVersion": "1.0.0"
}
```

#### GET `/api/devices`
Get all devices for current user.

**Headers:**
- `Authorization: Bearer <jwt_token>`

#### GET `/api/devices/:deviceId`
Get specific device details.

**Headers:**
- `Authorization: Bearer <jwt_token>`

### Vehicle Management

#### POST `/api/vehicles`
Add a new vehicle.

**Headers:**
- `Authorization: Bearer <jwt_token>`

**Request Body:**
```json
{
  "make": "Toyota",
  "model": "Camry",
  "year": 2020,
  "vin": "1HGBH41JXMN109186",
  "deviceId": "device_uuid"
}
```

#### GET `/api/vehicles`
Get all vehicles for current user.

**Headers:**
- `Authorization: Bearer <jwt_token>`

#### GET `/api/vehicles/:vehicleId`
Get specific vehicle details.

**Headers:**
- `Authorization: Bearer <jwt_token>`

### Battery SoH Data (Requires Active Subscription)

#### POST `/api/battery-soh/sync`
Upload battery SoH measurement from mobile app. **Requires active subscription.**

**Headers:**
- `Authorization: Bearer <jwt_token>`

**Request Body:**
```json
{
  "deviceId": "device_uuid",
  "vehicleId": "vehicle_uuid",
  "licensePlate": "ABC-123",
  "measurement": {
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
}
```

**Response:**
```json
{
  "success": true,
  "synced": 1,
  "skipped": 0
}
```

#### GET `/api/battery-soh`
Query historical battery SoH measurements. **Requires active subscription.**

**Headers:**
- `Authorization: Bearer <jwt_token>`

**Query Parameters:**
- `licensePlate` (optional) - Filter by license plate
- `vehicleId` (optional) - Filter by vehicle
- `deviceId` (optional) - Filter by device
- `startDate` (optional) - ISO 8601 date string
- `endDate` (optional) - ISO 8601 date string
- `limit` (optional) - Number of records (default: 100, max: 1000)
- `offset` (optional) - Pagination offset

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "timestamp": "2024-01-01T12:00:00Z",
      "licensePlate": "ABC-123",
      "sohPercentage": 85.5,
      "socPercentage": 75.0,
      "voltage": 350.5,
      "temperature": 25.3,
      "capacityRemainingKwh": 60.5
    }
  ],
  "pagination": {
    "total": 1000,
    "limit": 100,
    "offset": 0
  }
}
```

#### GET `/api/battery-soh/trend`
Get battery SoH measurement history over time for a vehicle. **Requires active subscription.**

**Headers:**
- `Authorization: Bearer <jwt_token>`

**Query Parameters:**
- `licensePlate` (required) - License plate to track
- `startDate` (optional) - ISO 8601 date string
- `endDate` (optional) - ISO 8601 date string
- `groupBy` (optional) - "day", "week", "month" (default: "day")

**Response:**
```json
{
  "success": true,
  "trend": [
    {
      "date": "2024-01-01",
      "avgSoh": 85.5,
      "minSoh": 84.2,
      "maxSoh": 86.1,
      "measurements": 10
    }
  ]
}
```

#### GET `/api/battery-soh/summary`
Get battery health summary for a vehicle based on all measurements. **Requires active subscription.**

**Headers:**
- `Authorization: Bearer <jwt_token>`

**Query Parameters:**
- `licensePlate` (required) - License plate to summarize

**Response:**
```json
{
  "success": true,
  "summary": {
    "licensePlate": "ABC-123",
    "totalMeasurements": 500,
    "avgSoh": 85.5,
    "minSoh": 82.1,
    "maxSoh": 88.3,
    "firstMeasurement": "2023-01-01T00:00:00Z",
    "lastMeasurement": "2024-01-01T12:00:00Z",
    "avgCapacityRemaining": 60.5,
    "sohDecline": -2.5  // Percentage decline over tracking period
  }
}
```

## Authentication & Security

### JWT Token Structure
- **Access Token:** Short-lived (15 minutes - 1 hour)
- **Refresh Token:** Long-lived (7-30 days)
- **Token Payload:**
  ```json
  {
    "userId": "uuid",
    "email": "user@example.com",
    "iat": 1234567890,
    "exp": 1234571490
  }
  ```

### Security Considerations
- Password hashing using bcrypt (salt rounds: 10-12)
- HTTPS only in production
- Rate limiting on authentication and payment endpoints
- CORS configuration for mobile app domains
- Input validation and sanitization
- SQL injection prevention (use parameterized queries)
- XSS protection
- Helmet.js for security headers
- **Subscription Access Control:** All battery SoH endpoints require active subscription middleware
- **Payment Security:** Never store full credit card numbers. Use payment processor tokens (Stripe)
- **Webhook Security:** Verify webhook signatures from payment processor
- **License Plate Privacy:** Consider encryption for license plate data if required by regulations

## Data Synchronization Strategy

### Conflict Resolution
- Use timestamps to determine most recent data
- Allow mobile app to specify sync strategy (merge, replace, skip)
- Handle duplicate data gracefully
- Support incremental sync with last sync timestamp

### Offline Support
- Mobile app stores data locally when offline
- Batch upload when connection restored
- Track sync status per data point
- Handle partial sync failures

### Data Validation
- Validate all incoming data against schemas
- Check data ranges (e.g., SoH 0-100%, SOC 0-100%, voltage > 0)
- Validate license plate format
- Sanitize all string inputs
- Validate timestamps are not in the future

### Subscription Access Control
- All battery SoH data endpoints require active subscription
- Middleware checks subscription status before processing requests
- Return appropriate error (403 Forbidden) if subscription expired
- Allow data upload but restrict data retrieval if subscription inactive

## Error Handling

### Standard Error Response Format
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {}
  }
}
```

### Common Error Codes
- `AUTH_REQUIRED` - Authentication required
- `AUTH_INVALID` - Invalid credentials
- `AUTH_EXPIRED` - Token expired
- `SUBSCRIPTION_REQUIRED` - Active subscription required
- `SUBSCRIPTION_EXPIRED` - Subscription has expired
- `PAYMENT_FAILED` - Payment processing failed
- `VALIDATION_ERROR` - Input validation failed
- `NOT_FOUND` - Resource not found
- `DUPLICATE_ENTRY` - Resource already exists
- `RATE_LIMIT_EXCEEDED` - Too many requests
- `SERVER_ERROR` - Internal server error

## Development Setup

### Prerequisites
- Node.js v18 or higher
- PostgreSQL database (see `../database/README.md`)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Set up environment variables:
```bash
cp .env.example .env
```

3. Configure `.env`:
```env
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://user:password@localhost:5432/ev_battery_soh
JWT_SECRET=your-secret-key-here
JWT_REFRESH_SECRET=your-refresh-secret-key-here
JWT_EXPIRES_IN=1h
JWT_REFRESH_EXPIRES_IN=7d
CORS_ORIGIN=http://localhost:3000

# Stripe Configuration
STRIPE_SECRET_KEY=sk_test_xxxxx
STRIPE_PUBLISHABLE_KEY=pk_test_xxxxx
STRIPE_WEBHOOK_SECRET=whsec_xxxxx
STRIPE_PRICE_ID_MONTHLY=price_xxxxx
STRIPE_PRICE_ID_ANNUAL=price_xxxxx
```

4. Run database migrations (if using Prisma/TypeORM):
```bash
npm run migrate
```

5. Start development server:
```bash
npm run dev
```

### Scripts
- `npm run dev` - Start development server with hot reload
- `npm run build` - Build TypeScript to JavaScript
- `npm start` - Start production server
- `npm test` - Run tests
- `npm run lint` - Run linter
- `npm run migrate` - Run database migrations

## Testing

### Test Structure
- Unit tests for services and utilities
- Integration tests for API endpoints
- Database tests with test database
- Authentication flow tests

### Test Tools
- Jest or Mocha for test framework
- Supertest for API testing
- Test database setup/teardown

## Deployment

### Production Considerations
- Use environment variables for all configuration
- Enable HTTPS/TLS
- Set up proper logging (Winston, Pino)
- Implement monitoring and alerting
- Database connection pooling
- Rate limiting
- Caching strategy (Redis optional)
- Backup strategy for database

### Recommended Hosting
- Heroku
- AWS (EC2, ECS, Lambda)
- Google Cloud Platform
- DigitalOcean
- Railway
- Render

## Performance Optimization

### Database
- Index frequently queried columns (timestamp, vehicleId, deviceId)
- Use database connection pooling
- Implement pagination for large datasets
- Consider partitioning for time-series data

### API
- Implement response caching where appropriate
- Use compression middleware
- Optimize JSON payload sizes
- Batch operations when possible

## Future Enhancements

- Real-time data streaming (WebSockets)
- Data export (CSV, JSON, PDF reports)
- Advanced battery health analytics and insights
- Battery degradation predictions using ML
- Push notifications for significant SoH changes
- OTA firmware update coordination
- Data visualization API endpoints
- Third-party integrations (warranty tracking, resale value estimation)
- Annual subscription plan option
- Family/shared vehicle plans
- Battery health reports and recommendations

## Resources

- [Express.js Documentation](https://expressjs.com/)
- [TypeScript Documentation](https://www.typescriptlang.org/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [JWT Best Practices](https://datatracker.ietf.org/doc/html/rfc8725)
- [Node.js Security Best Practices](https://nodejs.org/en/docs/guides/security/)

