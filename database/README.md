# PostgreSQL Database Schema

This document outlines the database schema design for the EV Battery SoH monitoring cloud backend. The database stores user accounts, subscription and payment information, device information, EV vehicle data, and battery State of Health (SoH) measurements.

## Database Overview

**Database Name:** `ev_battery_soh`  
**Database System:** PostgreSQL 12+  
**Character Encoding:** UTF-8  
**Timezone:** UTC (all timestamps stored in UTC)

## Schema Design Principles

1. **Normalization:** Properly normalized to reduce redundancy
2. **Indexing:** Strategic indexes for query performance
3. **Timestamps:** All timestamps in UTC with timezone support
4. **Soft Deletes:** Use `deleted_at` for soft deletion where appropriate
5. **UUIDs:** Use UUIDs for primary keys to avoid enumeration attacks
6. **Constraints:** Foreign keys, check constraints, and unique constraints
7. **Audit Fields:** Created/updated timestamps on all tables

## Entity Relationship Diagram

```
Users
  ├── Subscriptions (one-to-many)
  ├── Payments (one-to-many)
  ├── Devices (one-to-many)
  ├── Vehicles (one-to-many)
  └── UserSessions (one-to-many)

Subscriptions
  ├── Users (many-to-one)
  └── Payments (one-to-many)

Payments
  ├── Users (many-to-one)
  └── Subscriptions (many-to-one)

Devices
  ├── Users (many-to-one)
  ├── Vehicles (one-to-one, optional)
  └── BatterySoHData (one-to-many)

Vehicles
  ├── Users (many-to-one)
  ├── Devices (one-to-one, optional)
  └── BatterySoHData (one-to-many)

BatterySoHData
  ├── Devices (many-to-one)
  └── Vehicles (many-to-one)
```

## Tables

### 1. users

Stores user account information.

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    name VARCHAR(255) NOT NULL,
    email_verified BOOLEAN DEFAULT FALSE,
    email_verification_token VARCHAR(255),
    password_reset_token VARCHAR(255),
    password_reset_expires_at TIMESTAMP WITH TIME ZONE,
    preferences JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP WITH TIME ZONE
);

CREATE INDEX idx_users_email ON users(email) WHERE deleted_at IS NULL;
CREATE INDEX idx_users_email_verification_token ON users(email_verification_token);
CREATE INDEX idx_users_password_reset_token ON users(password_reset_token);
```

**Fields:**
- `id` - Unique user identifier (UUID)
- `email` - User email address (unique, indexed)
- `password_hash` - Bcrypt hashed password
- `name` - User's display name
- `email_verified` - Email verification status
- `email_verification_token` - Token for email verification
- `password_reset_token` - Token for password reset
- `password_reset_expires_at` - Password reset token expiration
- `preferences` - JSON object for user preferences (units, timezone, etc.)
- `created_at` - Account creation timestamp
- `updated_at` - Last update timestamp
- `deleted_at` - Soft delete timestamp (NULL if active)

**Indexes:**
- Primary key on `id`
- Unique index on `email` (excluding soft-deleted users)
- Index on `email_verification_token`
- Index on `password_reset_token`

### 2. user_sessions

Stores active user sessions and refresh tokens.

```sql
CREATE TABLE user_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    refresh_token VARCHAR(255) NOT NULL UNIQUE,
    device_info JSONB,
    ip_address INET,
    user_agent TEXT,
    expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    last_used_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_user_sessions_user_id ON user_sessions(user_id);
CREATE INDEX idx_user_sessions_refresh_token ON user_sessions(refresh_token);
CREATE INDEX idx_user_sessions_expires_at ON user_sessions(expires_at);
```

**Fields:**
- `id` - Session identifier (UUID)
- `user_id` - Foreign key to users table
- `refresh_token` - JWT refresh token (unique, indexed)
- `device_info` - JSON object with device information
- `ip_address` - Client IP address
- `user_agent` - Client user agent string
- `expires_at` - Session expiration timestamp
- `created_at` - Session creation timestamp
- `last_used_at` - Last token refresh timestamp

**Indexes:**
- Primary key on `id`
- Index on `user_id`
- Unique index on `refresh_token`
- Index on `expires_at` (for cleanup jobs)

### 3. devices

Stores ESP32 device information.

```sql
CREATE TABLE devices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    device_id VARCHAR(255) NOT NULL, -- MAC address or unique identifier
    name VARCHAR(255) NOT NULL,
    firmware_version VARCHAR(50),
    hardware_version VARCHAR(50),
    last_seen_at TIMESTAMP WITH TIME ZONE,
    is_active BOOLEAN DEFAULT TRUE,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP WITH TIME ZONE,
    UNIQUE(user_id, device_id)
);

CREATE INDEX idx_devices_user_id ON devices(user_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_devices_device_id ON devices(device_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_devices_last_seen_at ON devices(last_seen_at);
```

**Fields:**
- `id` - Device identifier (UUID)
- `user_id` - Foreign key to users table
- `device_id` - Unique device identifier (MAC address, etc.)
- `name` - User-friendly device name
- `firmware_version` - Current firmware version
- `hardware_version` - Hardware version
- `last_seen_at` - Last connection timestamp
- `is_active` - Device active status
- `metadata` - JSON object for additional device info
- `created_at` - Device registration timestamp
- `updated_at` - Last update timestamp
- `deleted_at` - Soft delete timestamp

**Indexes:**
- Primary key on `id`
- Unique constraint on `(user_id, device_id)`
- Index on `user_id`
- Index on `device_id`
- Index on `last_seen_at`

### 4. subscriptions

Stores user subscription information for monthly access to the app.

```sql
CREATE TABLE subscriptions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    status VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'canceled', 'expired', 'past_due', 'trialing')),
    plan_type VARCHAR(50) NOT NULL DEFAULT 'monthly' CHECK (plan_type IN ('monthly', 'annual')),
    current_period_start TIMESTAMP WITH TIME ZONE NOT NULL,
    current_period_end TIMESTAMP WITH TIME ZONE NOT NULL,
    cancel_at_period_end BOOLEAN DEFAULT FALSE,
    canceled_at TIMESTAMP WITH TIME ZONE,
    trial_start TIMESTAMP WITH TIME ZONE,
    trial_end TIMESTAMP WITH TIME ZONE,
    stripe_subscription_id VARCHAR(255) UNIQUE,
    stripe_customer_id VARCHAR(255),
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_subscriptions_user_id ON subscriptions(user_id);
CREATE INDEX idx_subscriptions_status ON subscriptions(status);
CREATE INDEX idx_subscriptions_stripe_subscription_id ON subscriptions(stripe_subscription_id);
CREATE INDEX idx_subscriptions_current_period_end ON subscriptions(current_period_end);
```

**Fields:**
- `id` - Subscription identifier (UUID)
- `user_id` - Foreign key to users table
- `status` - Subscription status: 'active', 'canceled', 'expired', 'past_due', 'trialing'
- `plan_type` - Subscription plan type: 'monthly' or 'annual'
- `current_period_start` - Start of current billing period
- `current_period_end` - End of current billing period (used to check access)
- `cancel_at_period_end` - Whether subscription will cancel at period end
- `canceled_at` - Timestamp when subscription was canceled
- `trial_start` - Trial period start timestamp
- `trial_end` - Trial period end timestamp
- `stripe_subscription_id` - Stripe subscription ID (if using Stripe)
- `stripe_customer_id` - Stripe customer ID (if using Stripe)
- `metadata` - JSON object for additional subscription info
- `created_at` - Subscription creation timestamp
- `updated_at` - Last update timestamp

**Indexes:**
- Primary key on `id`
- Index on `user_id`
- Index on `status`
- Unique index on `stripe_subscription_id`
- Index on `current_period_end` (for checking expired subscriptions)

### 5. payments

Stores payment transaction information.

```sql
CREATE TABLE payments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    subscription_id UUID REFERENCES subscriptions(id) ON DELETE SET NULL,
    amount DECIMAL(10, 2) NOT NULL CHECK (amount >= 0),
    currency VARCHAR(3) NOT NULL DEFAULT 'USD',
    status VARCHAR(20) NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'succeeded', 'failed', 'refunded', 'canceled')),
    payment_method VARCHAR(50) NOT NULL DEFAULT 'card',
    stripe_payment_intent_id VARCHAR(255) UNIQUE,
    stripe_charge_id VARCHAR(255),
    description TEXT,
    receipt_url TEXT,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_payments_user_id ON payments(user_id);
CREATE INDEX idx_payments_subscription_id ON payments(subscription_id);
CREATE INDEX idx_payments_status ON payments(status);
CREATE INDEX idx_payments_stripe_payment_intent_id ON payments(stripe_payment_intent_id);
CREATE INDEX idx_payments_created_at ON payments(created_at DESC);
```

**Fields:**
- `id` - Payment identifier (UUID)
- `user_id` - Foreign key to users table
- `subscription_id` - Foreign key to subscriptions table (optional, for subscription payments)
- `amount` - Payment amount (non-negative)
- `currency` - Currency code (ISO 4217, e.g., 'USD', 'EUR')
- `status` - Payment status: 'pending', 'succeeded', 'failed', 'refunded', 'canceled'
- `payment_method` - Payment method type (e.g., 'card', 'paypal')
- `stripe_payment_intent_id` - Stripe payment intent ID (if using Stripe)
- `stripe_charge_id` - Stripe charge ID (if using Stripe)
- `description` - Payment description
- `receipt_url` - URL to payment receipt
- `metadata` - JSON object for additional payment info
- `created_at` - Payment creation timestamp
- `updated_at` - Last update timestamp

**Indexes:**
- Primary key on `id`
- Index on `user_id`
- Index on `subscription_id`
- Index on `status`
- Unique index on `stripe_payment_intent_id`
- Index on `created_at` (DESC for recent-first queries)

### 6. vehicles

Stores EV vehicle information associated with users and devices. License plate is used for tracking battery health over time.

```sql
CREATE TABLE vehicles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    device_id UUID REFERENCES devices(id) ON DELETE SET NULL,
    make VARCHAR(100) NOT NULL,
    model VARCHAR(100) NOT NULL,
    year INTEGER NOT NULL CHECK (year >= 1900 AND year <= 2100),
    vin VARCHAR(17) UNIQUE,
    license_plate VARCHAR(20) NOT NULL,
    battery_capacity_kwh DECIMAL(6, 2),
    battery_type VARCHAR(50),
    is_primary BOOLEAN DEFAULT FALSE,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP WITH TIME ZONE,
    UNIQUE(user_id, license_plate)
);

CREATE INDEX idx_vehicles_user_id ON vehicles(user_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_vehicles_device_id ON vehicles(device_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_vehicles_license_plate ON vehicles(license_plate) WHERE deleted_at IS NULL;
CREATE INDEX idx_vehicles_vin ON vehicles(vin) WHERE deleted_at IS NULL;
```

**Fields:**
- `id` - Vehicle identifier (UUID)
- `user_id` - Foreign key to users table
- `device_id` - Foreign key to devices table (optional)
- `make` - EV manufacturer (e.g., 'Tesla', 'Nissan', 'Chevrolet')
- `model` - EV model (e.g., 'Model 3', 'Leaf', 'Bolt')
- `year` - Manufacturing year (1900-2100)
- `vin` - Vehicle Identification Number (unique, optional)
- `license_plate` - License plate number (required, used for tracking battery health over time)
- `battery_capacity_kwh` - Original battery capacity in kWh
- `battery_type` - Battery chemistry type (e.g., 'Li-ion', 'LFP')
- `is_primary` - Primary vehicle flag
- `metadata` - JSON object for additional vehicle info
- `created_at` - Vehicle creation timestamp
- `updated_at` - Last update timestamp
- `deleted_at` - Soft delete timestamp

**Indexes:**
- Primary key on `id`
- Unique constraint on `(user_id, license_plate)` - one vehicle per license plate per user
- Index on `user_id`
- Index on `device_id`
- Index on `license_plate` (for tracking battery health over time)
- Unique index on `vin` (excluding soft-deleted)

### 7. battery_soh_data

Stores battery State of Health (SoH) measurements collected from devices. Each record represents a discrete measurement taken by a mechanic or car salesperson. Measurements are tracked by license plate to enable viewing a vehicle's battery health history over time.

```sql
CREATE TABLE battery_soh_data (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    device_id UUID NOT NULL REFERENCES devices(id) ON DELETE CASCADE,
    vehicle_id UUID REFERENCES vehicles(id) ON DELETE SET NULL,
    license_plate VARCHAR(20) NOT NULL,
    timestamp TIMESTAMP WITH TIME ZONE NOT NULL,
    
    -- Battery SoH Metrics
    soh_percentage DECIMAL(5, 2) NOT NULL CHECK (soh_percentage >= 0 AND soh_percentage <= 100),
    soh_method VARCHAR(50), -- e.g., 'capacity_fade', 'internal_resistance', 'voltage_curve', 'combined'
    
    -- Battery Parameters
    soc_percentage DECIMAL(5, 2) CHECK (soc_percentage >= 0 AND soc_percentage <= 100), -- State of Charge
    voltage DECIMAL(8, 2), -- Battery pack voltage (V)
    current DECIMAL(8, 2), -- Battery current (A, positive = discharge, negative = charge)
    temperature DECIMAL(5, 2), -- Battery temperature (°C)
    cell_voltage_min DECIMAL(6, 3), -- Minimum cell voltage (V)
    cell_voltage_max DECIMAL(6, 3), -- Maximum cell voltage (V)
    cell_voltage_avg DECIMAL(6, 3), -- Average cell voltage (V)
    cell_voltage_stddev DECIMAL(6, 3), -- Cell voltage standard deviation (V)
    
    -- Capacity Metrics
    capacity_remaining_kwh DECIMAL(6, 2), -- Remaining capacity (kWh)
    capacity_original_kwh DECIMAL(6, 2), -- Original capacity (kWh)
    capacity_fade_percentage DECIMAL(5, 2), -- Capacity fade percentage
    
    -- Resistance Metrics
    internal_resistance_mohm DECIMAL(8, 2), -- Internal resistance (mΩ)
    
    -- Charge/Discharge Metrics
    charge_cycles INTEGER, -- Total charge cycles
    charge_efficiency DECIMAL(5, 2), -- Charge efficiency percentage
    discharge_efficiency DECIMAL(5, 2), -- Discharge efficiency percentage
    
    -- Additional Data
    raw_data JSONB, -- Raw battery data from device
    metadata JSONB DEFAULT '{}', -- Additional metadata
    
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_battery_soh_data_device_id ON battery_soh_data(device_id);
CREATE INDEX idx_battery_soh_data_vehicle_id ON battery_soh_data(vehicle_id);
CREATE INDEX idx_battery_soh_data_license_plate ON battery_soh_data(license_plate);
CREATE INDEX idx_battery_soh_data_timestamp ON battery_soh_data(timestamp DESC);
CREATE INDEX idx_battery_soh_data_license_timestamp ON battery_soh_data(license_plate, timestamp DESC);
CREATE INDEX idx_battery_soh_data_vehicle_timestamp ON battery_soh_data(vehicle_id, timestamp DESC) WHERE vehicle_id IS NOT NULL;
```

**Fields:**
- `id` - Data point identifier (UUID)
- `device_id` - Foreign key to devices table
- `vehicle_id` - Foreign key to vehicles table (optional, for easier querying)
- `license_plate` - License plate number (required for tracking battery health over time)
- `timestamp` - Data collection timestamp (indexed)
- `soh_percentage` - State of Health percentage (0-100)
- `soh_method` - Method used to calculate SoH (e.g., 'capacity_fade', 'internal_resistance', 'voltage_curve', 'combined')
- `soc_percentage` - State of Charge percentage (0-100)
- `voltage` - Battery pack voltage in volts
- `current` - Battery current in amperes (positive = discharge, negative = charge)
- `temperature` - Battery temperature in Celsius
- `cell_voltage_min` - Minimum cell voltage in volts
- `cell_voltage_max` - Maximum cell voltage in volts
- `cell_voltage_avg` - Average cell voltage in volts
- `cell_voltage_stddev` - Cell voltage standard deviation (indicates cell balance)
- `capacity_remaining_kwh` - Remaining battery capacity in kWh
- `capacity_original_kwh` - Original battery capacity in kWh
- `capacity_fade_percentage` - Capacity fade percentage
- `internal_resistance_mohm` - Internal resistance in milliohms
- `charge_cycles` - Total number of charge cycles
- `charge_efficiency` - Charge efficiency percentage
- `discharge_efficiency` - Discharge efficiency percentage
- `raw_data` - JSON object for additional/raw battery data from device
- `metadata` - JSON object for additional metadata
- `created_at` - Record creation timestamp

**Indexes:**
- Primary key on `id`
- Index on `device_id`
- Index on `vehicle_id`
- Index on `license_plate` (critical for tracking battery health over time)
- Index on `timestamp` (DESC for recent-first queries)
- Composite index on `(license_plate, timestamp DESC)` for license plate-specific queries
- Composite index on `(vehicle_id, timestamp DESC)` for vehicle-specific queries

## Database Setup Script

### Initial Setup

```sql
-- Create database
CREATE DATABASE ev_battery_soh
    WITH ENCODING 'UTF8'
    LC_COLLATE = 'en_US.UTF-8'
    LC_CTYPE = 'en_US.UTF-8'
    TEMPLATE template0;

-- Connect to database
\c ev_battery_soh

-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Enable PostGIS extension (optional, for spatial queries)
CREATE EXTENSION IF NOT EXISTS postgis;

-- Create all tables (run CREATE TABLE statements above)
-- ...

-- Create updated_at trigger function
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ language 'plpgsql';

-- Apply updated_at triggers
CREATE TRIGGER update_users_updated_at BEFORE UPDATE ON users
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_devices_updated_at BEFORE UPDATE ON devices
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_vehicles_updated_at BEFORE UPDATE ON vehicles
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_subscriptions_updated_at BEFORE UPDATE ON subscriptions
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_payments_updated_at BEFORE UPDATE ON payments
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

## Migration Strategy

### Using Prisma

1. Define schema in `prisma/schema.prisma`
2. Generate migration: `npx prisma migrate dev --name init`
3. Apply migration: `npx prisma migrate deploy`

### Using TypeORM

1. Define entities in TypeScript
2. Generate migration: `npm run typeorm migration:generate -- -n Init`
3. Run migration: `npm run typeorm migration:run`

### Using Knex.js

1. Create migration files in `migrations/` folder
2. Run migrations: `npx knex migrate:latest`

## Data Retention & Archival

### Partitioning Strategy (Optional)

For high-volume data, consider partitioning `battery_soh_data` by time:

```sql
-- Partition by month
CREATE TABLE battery_soh_data (
    -- columns
) PARTITION BY RANGE (timestamp);

-- Create monthly partitions
CREATE TABLE battery_soh_data_2024_01 PARTITION OF battery_soh_data
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
```

### Archival Strategy

- Keep recent data (last 1-2 years) in main table
- Archive older data to separate tables or cold storage
- Implement automated archival jobs

## Backup Strategy

1. **Daily Full Backups:** Complete database dump
2. **Continuous WAL Archiving:** Write-Ahead Log archiving for point-in-time recovery
3. **Offsite Backup:** Store backups in separate location/cloud
4. **Test Restores:** Regularly test backup restoration

## Performance Optimization

### Query Optimization
- Use EXPLAIN ANALYZE to optimize slow queries
- Ensure proper indexes are used
- Consider materialized views for complex aggregations
- Use connection pooling (pgBouncer, PgPool)

### Maintenance
- Regular VACUUM and ANALYZE
- Monitor table bloat
- Update statistics regularly
- Consider table partitioning for large tables

## Security Considerations

1. **User Permissions:** Create dedicated database user with minimal privileges
2. **Connection Security:** Use SSL/TLS for database connections
3. **Parameterized Queries:** Always use parameterized queries to prevent SQL injection
4. **Encryption:** Consider encrypting sensitive fields (VIN, license plate, payment information)
5. **Audit Logging:** Log all database access and changes
6. **Payment Data:** Never store full credit card numbers. Use payment processor tokens (Stripe, etc.)
7. **Subscription Access Control:** Always verify subscription status before allowing access to battery SoH data

## Sample Queries

### Get recent battery SoH data for a vehicle (by license plate)
```sql
SELECT * FROM battery_soh_data
WHERE license_plate = 'ABC-123'
ORDER BY timestamp DESC
LIMIT 100;
```

### Get battery SoH trend over time for a license plate
```sql
SELECT 
    DATE(timestamp) as date,
    AVG(soh_percentage) as avg_soh,
    MIN(soh_percentage) as min_soh,
    MAX(soh_percentage) as max_soh,
    COUNT(*) as measurements
FROM battery_soh_data
WHERE license_plate = 'ABC-123'
  AND timestamp >= NOW() - INTERVAL '1 year'
GROUP BY DATE(timestamp)
ORDER BY date DESC;
```

### Check if user has active subscription
```sql
SELECT * FROM subscriptions
WHERE user_id = 'user-uuid'
  AND status = 'active'
  AND current_period_end > NOW()
ORDER BY created_at DESC
LIMIT 1;
```

### Get payment history for a user
```sql
SELECT * FROM payments
WHERE user_id = 'user-uuid'
ORDER BY created_at DESC
LIMIT 50;
```

### Get battery health summary for a vehicle
```sql
SELECT 
    license_plate,
    COUNT(*) as total_measurements,
    AVG(soh_percentage) as avg_soh,
    MIN(soh_percentage) as min_soh,
    MAX(soh_percentage) as max_soh,
    MIN(timestamp) as first_measurement,
    MAX(timestamp) as last_measurement,
    AVG(capacity_remaining_kwh) as avg_capacity_remaining
FROM battery_soh_data
WHERE license_plate = 'ABC-123'
GROUP BY license_plate;
```

### Find vehicles with declining battery health
```sql
WITH recent_soh AS (
    SELECT 
        license_plate,
        AVG(soh_percentage) as recent_avg_soh
    FROM battery_soh_data
    WHERE timestamp >= NOW() - INTERVAL '30 days'
    GROUP BY license_plate
),
older_soh AS (
    SELECT 
        license_plate,
        AVG(soh_percentage) as older_avg_soh
    FROM battery_soh_data
    WHERE timestamp >= NOW() - INTERVAL '90 days'
      AND timestamp < NOW() - INTERVAL '30 days'
    GROUP BY license_plate
)
SELECT 
    r.license_plate,
    r.recent_avg_soh,
    o.older_avg_soh,
    (r.recent_avg_soh - o.older_avg_soh) as soh_decline
FROM recent_soh r
JOIN older_soh o ON r.license_plate = o.license_plate
WHERE (r.recent_avg_soh - o.older_avg_soh) < -2  -- More than 2% decline
ORDER BY soh_decline ASC;
```

## Resources

- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [PostGIS Documentation](https://postgis.net/documentation/)
- [Prisma Documentation](https://www.prisma.io/docs/)
- [TypeORM Documentation](https://typeorm.io/)
- [Knex.js Documentation](https://knexjs.org/)

