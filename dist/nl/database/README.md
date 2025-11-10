# PostgreSQL Database Schema

Dit document beschrijft het database schema ontwerp voor de EV Battery SoH monitoring cloud backend. De database slaat gebruikersaccounts, abonnement en betalingsinformatie, apparaatinformatie, EV voertuigdata en batterij State of Health (SoH) metingen op.

## Database Overzicht

**Database Naam:** `ev_battery_soh`  
**Database Systeem:** PostgreSQL 12+  
**Karakter Encoding:** UTF-8  
**Tijdzone:** UTC (alle timestamps opgeslagen in UTC)

## Schema Ontwerpprincipes

1. **Normalisatie:** Goed genormaliseerd om redundantie te verminderen
2. **Indexering:** Strategische indexen voor query prestaties
3. **Timestamps:** Alle timestamps in UTC met tijdzone ondersteuning
4. **Soft Deletes:** Gebruik `deleted_at` voor soft deletion waar passend
5. **UUIDs:** Gebruik UUIDs voor primaire sleutels om enumeratie aanvallen te vermijden
6. **Constraints:** Foreign keys, check constraints en unique constraints
7. **Audit Velden:** Aangemaakt/bijgewerkt timestamps op alle tabellen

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

## Tabellen

### 1. users

Slaat gebruikersaccountinformatie op.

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

**Velden:**
- `id` - Unieke gebruikersidentifier (UUID)
- `email` - Gebruikers e-mailadres (uniek, geïndexeerd)
- `password_hash` - Bcrypt gehasht wachtwoord
- `name` - Gebruikers weergavenaam
- `email_verified` - E-mail verificatiestatus
- `email_verification_token` - Token voor e-mail verificatie
- `password_reset_token` - Token voor wachtwoord reset
- `password_reset_expires_at` - Wachtwoord reset token verloopdatum
- `preferences` - JSON object voor gebruikersvoorkeuren (eenheden, tijdzone, etc.)
- `created_at` - Account aanmaaktimestamp
- `updated_at` - Laatste update timestamp
- `deleted_at` - Soft delete timestamp (NULL indien actief)

**Indexen:**
- Primaire sleutel op `id`
- Unieke index op `email` (exclusief soft-deleted gebruikers)
- Index op `email_verification_token`
- Index op `password_reset_token`

### 2. user_sessions

Slaat actieve gebruikerssessies en refresh tokens op.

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

**Velden:**
- `id` - Sessie identifier (UUID)
- `user_id` - Foreign key naar users tabel
- `refresh_token` - JWT refresh token (uniek, geïndexeerd)
- `device_info` - JSON object met apparaatinformatie
- `ip_address` - Client IP adres
- `user_agent` - Client user agent string
- `expires_at` - Sessie verloop timestamp
- `created_at` - Sessie aanmaaktimestamp
- `last_used_at` - Laatste token refresh timestamp

**Indexen:**
- Primaire sleutel op `id`
- Index op `user_id`
- Unieke index op `refresh_token`
- Index op `expires_at` (voor cleanup jobs)

### 3. devices

Slaat ESP32 apparaatinformatie op.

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

**Velden:**
- `id` - Apparaat identifier (UUID)
- `user_id` - Foreign key naar users tabel
- `device_id` - Unieke apparaat identifier (MAC adres, etc.)
- `name` - Gebruiksvriendelijke apparaatnaam
- `firmware_version` - Huidige firmware versie
- `hardware_version` - Hardware versie
- `last_seen_at` - Laatste verbinding timestamp
- `is_active` - Apparaat actieve status
- `metadata` - JSON object voor aanvullende apparaatinfo
- `created_at` - Apparaat registratie timestamp
- `updated_at` - Laatste update timestamp
- `deleted_at` - Soft delete timestamp

**Indexen:**
- Primaire sleutel op `id`
- Unieke constraint op `(user_id, device_id)`
- Index op `user_id`
- Index op `device_id`
- Index op `last_seen_at`

### 4. subscriptions

Slaat gebruikersabonnementsinformatie op voor maandelijkse toegang tot de app.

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

**Velden:**
- `id` - Abonnement identifier (UUID)
- `user_id` - Foreign key naar users tabel
- `status` - Abonnementsstatus: 'active', 'canceled', 'expired', 'past_due', 'trialing'
- `plan_type` - Abonnementsplan type: 'monthly' of 'annual'
- `current_period_start` - Start van huidige factureringsperiode
- `current_period_end` - Einde van huidige factureringsperiode (gebruikt om toegang te controleren)
- `cancel_at_period_end` - Of abonnement annuleert aan einde periode
- `canceled_at` - Timestamp wanneer abonnement werd geannuleerd
- `trial_start` - Trial periode start timestamp
- `trial_end` - Trial periode einde timestamp
- `stripe_subscription_id` - Stripe abonnement ID (indien gebruik van Stripe)
- `stripe_customer_id` - Stripe klant ID (indien gebruik van Stripe)
- `metadata` - JSON object voor aanvullende abonnementsinfo
- `created_at` - Abonnement aanmaaktimestamp
- `updated_at` - Laatste update timestamp

**Indexen:**
- Primaire sleutel op `id`
- Index op `user_id`
- Index op `status`
- Unieke index op `stripe_subscription_id`
- Index op `current_period_end` (voor controle verlopen abonnementen)

### 5. payments

Slaat betalingstransactieinformatie op.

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

**Velden:**
- `id` - Betaling identifier (UUID)
- `user_id` - Foreign key naar users tabel
- `subscription_id` - Foreign key naar subscriptions tabel (optioneel, voor abonnementsbetalingen)
- `amount` - Betalingsbedrag (niet-negatief)
- `currency` - Valutacode (ISO 4217, bijv. 'USD', 'EUR')
- `status` - Betalingsstatus: 'pending', 'succeeded', 'failed', 'refunded', 'canceled'
- `payment_method` - Betalingsmethode type (bijv. 'card', 'paypal')
- `stripe_payment_intent_id` - Stripe payment intent ID (indien gebruik van Stripe)
- `stripe_charge_id` - Stripe charge ID (indien gebruik van Stripe)
- `description` - Betalingsbeschrijving
- `receipt_url` - URL naar betalingsbewijs
- `metadata` - JSON object voor aanvullende betalingsinfo
- `created_at` - Betaling aanmaaktimestamp
- `updated_at` - Laatste update timestamp

**Indexen:**
- Primaire sleutel op `id`
- Index op `user_id`
- Index op `subscription_id`
- Index op `status`
- Unieke index op `stripe_payment_intent_id`
- Index op `created_at` (DESC voor recent-eerst queries)

### 6. vehicles

Slaat EV voertuiginformatie op gekoppeld aan gebruikers en apparaten. Kenteken wordt gebruikt voor het volgen van batterijgezondheid over tijd.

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

**Velden:**
- `id` - Voertuig identifier (UUID)
- `user_id` - Foreign key naar users tabel
- `device_id` - Foreign key naar devices tabel (optioneel)
- `make` - EV fabrikant (bijv. 'Tesla', 'Nissan', 'Chevrolet')
- `model` - EV model (bijv. 'Model 3', 'Leaf', 'Bolt')
- `year` - Productiejaar (1900-2100)
- `vin` - Vehicle Identification Number (uniek, optioneel)
- `license_plate` - Kentekennummer (vereist, gebruikt voor het volgen van batterijgezondheid over tijd)
- `battery_capacity_kwh` - Originele batterijcapaciteit in kWh
- `battery_type` - Batterijchemie type (bijv. 'Li-ion', 'LFP')
- `is_primary` - Primaire voertuig vlag
- `metadata` - JSON object voor aanvullende voertuiginfo
- `created_at` - Voertuig aanmaaktimestamp
- `updated_at` - Laatste update timestamp
- `deleted_at` - Soft delete timestamp

**Indexen:**
- Primaire sleutel op `id`
- Unieke constraint op `(user_id, license_plate)` - één voertuig per kenteken per gebruiker
- Index op `user_id`
- Index op `device_id`
- Index op `license_plate` (voor het volgen van batterijgezondheid over tijd)
- Unieke index op `vin` (exclusief soft-deleted)

### 7. battery_soh_data

Slaat batterij State of Health (SoH) metingen op verzameld van apparaten. Elke record vertegenwoordigt een discrete meting genomen door een monteur of autoverkoper. Metingen worden bijgehouden op kenteken om het bekijken van een voertuig's batterijgezondheidsgeschiedenis over tijd mogelijk te maken.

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

**Velden:**
- `id` - Datapunt identifier (UUID)
- `device_id` - Foreign key naar devices tabel
- `vehicle_id` - Foreign key naar vehicles tabel (optioneel, voor eenvoudigere querying)
- `license_plate` - Kentekennummer (vereist voor het volgen van batterijgezondheid over tijd)
- `timestamp` - Data verzameling timestamp (geïndexeerd)
- `soh_percentage` - State of Health percentage (0-100)
- `soh_method` - Methode gebruikt om SoH te berekenen (bijv. 'capacity_fade', 'internal_resistance', 'voltage_curve', 'combined')
- `soc_percentage` - State of Charge percentage (0-100)
- `voltage` - Batterijpack spanning in volt
- `current` - Batterijstroom in ampère (positief = ontladen, negatief = laden)
- `temperature` - Batterijtemperatuur in Celsius
- `cell_voltage_min` - Minimale celspanning in volt
- `cell_voltage_max` - Maximale celspanning in volt
- `cell_voltage_avg` - Gemiddelde celspanning in volt
- `cell_voltage_stddev` - Celspanning standaarddeviatie (geeft celbalans aan)
- `capacity_remaining_kwh` - Resterende batterijcapaciteit in kWh
- `capacity_original_kwh` - Originele batterijcapaciteit in kWh
- `capacity_fade_percentage` - Capaciteitsverval percentage
- `internal_resistance_mohm` - Interne weerstand in milliohm
- `charge_cycles` - Totaal aantal laadcycli
- `charge_efficiency` - Laadefficiëntie percentage
- `discharge_efficiency` - Ontlaadefficiëntie percentage
- `raw_data` - JSON object voor aanvullende/ruwe batterijdata van apparaat
- `metadata` - JSON object voor aanvullende metadata
- `created_at` - Record aanmaaktimestamp

**Indexen:**
- Primaire sleutel op `id`
- Index op `device_id`
- Index op `vehicle_id`
- Index op `license_plate` (kritisch voor het volgen van batterijgezondheid over tijd)
- Index op `timestamp` (DESC voor recent-eerst queries)
- Samengestelde index op `(license_plate, timestamp DESC)` voor kenteken-specifieke queries
- Samengestelde index op `(vehicle_id, timestamp DESC)` voor voertuig-specifieke queries

## Database Setup Script

### Initiële Setup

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

## Migratie Strategie

### Met Prisma

1. Definieer schema in `prisma/schema.prisma`
2. Genereer migratie: `npx prisma migrate dev --name init`
3. Pas migratie toe: `npx prisma migrate deploy`

### Met TypeORM

1. Definieer entities in TypeScript
2. Genereer migratie: `npm run typeorm migration:generate -- -n Init`
3. Voer migratie uit: `npm run typeorm migration:run`

### Met Knex.js

1. Maak migratiebestanden in `migrations/` map
2. Voer migraties uit: `npx knex migrate:latest`

## Data Retentie & Archivering

### Partitionering Strategie (Optioneel)

Voor hoogvolume data, overweeg partitionering van `battery_soh_data` op tijd:

```sql
-- Partition by month
CREATE TABLE battery_soh_data (
    -- columns
) PARTITION BY RANGE (timestamp);

-- Create monthly partitions
CREATE TABLE battery_soh_data_2024_01 PARTITION OF battery_soh_data
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
```

### Archiveringsstrategie

- Houd recente data (laatste 1-2 jaar) in hoofdtabel
- Archiveer oudere data naar aparte tabellen of cold storage
- Implementeer geautomatiseerde archiveringsjobs

## Backup Strategie

1. **Dagelijkse Volledige Backups:** Complete database dump
2. **Continue WAL Archivering:** Write-Ahead Log archivering voor point-in-time recovery
3. **Offsite Backup:** Sla backups op op aparte locatie/cloud
4. **Test Restores:** Test regelmatig backup herstel

## Prestatie Optimalisatie

### Query Optimalisatie
- Gebruik EXPLAIN ANALYZE om trage queries te optimaliseren
- Zorg dat juiste indexen worden gebruikt
- Overweeg materialized views voor complexe aggregaties
- Gebruik verbindingspooling (pgBouncer, PgPool)

### Onderhoud
- Regelmatig VACUUM en ANALYZE
- Monitor tabel bloat
- Update statistieken regelmatig
- Overweeg tabel partitionering voor grote tabellen

## Beveiligingsoverwegingen

1. **Gebruikers Permissies:** Maak toegewijde database gebruiker met minimale privileges
2. **Verbindingsbeveiliging:** Gebruik SSL/TLS voor database verbindingen
3. **Geparametriseerde Queries:** Gebruik altijd geparametriseerde queries om SQL injectie te voorkomen
4. **Encryptie:** Overweeg encryptie voor gevoelige velden (VIN, kenteken, betalingsinformatie)
5. **Audit Logging:** Log alle database toegang en wijzigingen
6. **Betalingsdata:** Sla nooit volledige creditcardnummers op. Gebruik betalingsverwerker tokens (Stripe, etc.)
7. **Abonnement Toegangscontrole:** Verifieer altijd abonnementsstatus voordat toegang tot batterij SoH data wordt toegestaan

## Voorbeeld Queries

### Haal recente batterij SoH data op voor een voertuig (op kenteken)
```sql
SELECT * FROM battery_soh_data
WHERE license_plate = 'ABC-123'
ORDER BY timestamp DESC
LIMIT 100;
```

### Haal batterij SoH trend over tijd op voor een kenteken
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

### Controleer of gebruiker actief abonnement heeft
```sql
SELECT * FROM subscriptions
WHERE user_id = 'user-uuid'
  AND status = 'active'
  AND current_period_end > NOW()
ORDER BY created_at DESC
LIMIT 1;
```

### Haal betalingsgeschiedenis op voor een gebruiker
```sql
SELECT * FROM payments
WHERE user_id = 'user-uuid'
ORDER BY created_at DESC
LIMIT 50;
```

### Haal batterijgezondheidssamenvatting op voor een voertuig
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

### Vind voertuigen met dalende batterijgezondheid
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

## Bronnen

- [PostgreSQL Documentatie](https://www.postgresql.org/docs/)
- [PostGIS Documentatie](https://postgis.net/documentation/)
- [Prisma Documentatie](https://www.prisma.io/docs/)
- [TypeORM Documentatie](https://typeorm.io/)
- [Knex.js Documentatie](https://knexjs.org/)

