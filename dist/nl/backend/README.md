# EV Battery SoH Backend API

Een Node.js, Express en TypeScript backend service voor gebruikersregistratie, authenticatie, abonnementsbeheer, betalingsverwerking en cloud dataopslag voor het EV Battery State of Health (SoH) monitoringssysteem.

## Overzicht

De backend biedt cloudopslag en synchronisatiemogelijkheden voor EV batterij SoH metingen verzameld door het ESP32 apparaat en mobiele app. Monteurs en autoverkopers kunnen accounts registreren, authenticeren, abonneren op maandelijkse plannen en hun batterijgezondheidsmetingen synchroniseren naar de cloud voor administratie en analyse. De app is afgeschermd met maandelijks abonnement, vereist actieve abonnementsstatus om batterij SoH functies te gebruiken.

## Systeem Architectuur

### Data Flow
```
ESP32 Device → Bluetooth → Mobile App → HTTP/HTTPS → Backend API → PostgreSQL Database
```

### Belangrijkste Componenten
1. **Gebruikersbeheer** - Registratie, authenticatie en profielbeheer (voor monteurs en autoverkopers)
2. **Abonnementsbeheer** - Maandelijkse abonnementsplannen, status tracking en toegangscontrole
3. **Betalingsverwerking** - Betalingsafhandeling via Stripe of vergelijkbare betalingsverwerker
4. **Data Synchronisatie** - Ontvangen en opslaan van batterij SoH metingen van mobiele apps
5. **Data Ophalen** - API endpoints voor het opvragen van historische batterijmetingen op kenteken (vereist actief abonnement)
6. **Apparaatbeheer** - Apparaten koppelen aan gebruikersaccounts
7. **Voertuigbeheer** - Beheren van voertuiginformatie voor metingen (bijgehouden op kenteken)

## Technologie Stack

- **Runtime:** Node.js (v18+ aanbevolen)
- **Framework:** Express.js
- **Taal:** TypeScript
- **Database:** PostgreSQL (zie `../database/README.md`)
- **Authenticatie:** JWT (JSON Web Tokens)
- **Betalingsverwerking:** Stripe (of vergelijkbare betalingsverwerker)
- **Validatie:** Express Validator of Zod
- **ORM/Query Builder:** Prisma, TypeORM, of Knex.js
- **Omgeving:** dotenv voor configuratie

## Project Structuur

```
backend/
├── src/
│   ├── config/          # Configuratiebestanden
│   │   ├── database.ts  # Database verbinding
│   │   └── env.ts       # Omgevingsvariabelen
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
│   │   ├── subscription.middleware.ts  # Controleer abonnementsstatus
│   │   ├── error.middleware.ts
│   │   └── validation.middleware.ts
│   ├── models/          # Data modellen/types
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
│   ├── services/        # Business logica
│   │   ├── auth.service.ts
│   │   ├── user.service.ts
│   │   ├── subscription.service.ts
│   │   ├── payment.service.ts
│   │   ├── device.service.ts
│   │   └── battery-soh.service.ts
│   ├── utils/           # Utility functies
│   │   ├── logger.ts
│   │   └── helpers.ts
│   └── app.ts           # Express app setup
│   └── server.ts        # Server entry point
├── tests/               # Test bestanden
├── .env.example         # Omgevingsvariabelen template
├── package.json
├── tsconfig.json
└── README.md
```

## API Endpoints

### Authenticatie

#### POST `/api/auth/register`
Registreer een nieuw gebruikersaccount.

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
Authenticeer gebruiker en ontvang JWT token.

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
Vernieuw JWT token.

**Headers:**
- `Authorization: Bearer <refresh_token>`

### Gebruikersbeheer

#### GET `/api/users/me`
Haal huidig gebruikersprofiel op.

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
Update gebruikersprofiel.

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

### Abonnementsbeheer

#### GET `/api/subscriptions/me`
Haal huidige gebruiker's abonnementsstatus op.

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
Maak een nieuw abonnement (maandelijks plan).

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
Annuleer abonnement (annuleert aan einde periode).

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
Heractiveer een geannuleerd abonnement.

**Headers:**
- `Authorization: Bearer <jwt_token>`

### Betalingsbeheer

#### GET `/api/payments`
Haal betalingsgeschiedenis op voor huidige gebruiker.

**Headers:**
- `Authorization: Bearer <jwt_token>`

**Query Parameters:**
- `limit` (optioneel) - Aantal records (standaard: 50, max: 100)
- `offset` (optioneel) - Paginatie offset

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
Haal specifieke betalingsdetails op.

**Headers:**
- `Authorization: Bearer <jwt_token>`

#### POST `/api/payments/webhook`
Webhook endpoint voor betalingsverwerker (Stripe) events.

**Headers:**
- `Stripe-Signature: <signature>` (Stripe webhook signature)

**Notitie:** Dit endpoint moet webhook signatures verifiëren en events afhandelen zoals:
- `payment_intent.succeeded`
- `payment_intent.payment_failed`
- `customer.subscription.updated`
- `customer.subscription.deleted`

### Apparaatbeheer

#### POST `/api/devices`
Registreer een nieuw ESP32 apparaat.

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
Haal alle apparaten op voor huidige gebruiker.

**Headers:**
- `Authorization: Bearer <jwt_token>`

#### GET `/api/devices/:deviceId`
Haal specifieke apparaatdetails op.

**Headers:**
- `Authorization: Bearer <jwt_token>`

### Voertuigbeheer

#### POST `/api/vehicles`
Voeg een nieuw voertuig toe.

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
Haal alle voertuigen op voor huidige gebruiker.

**Headers:**
- `Authorization: Bearer <jwt_token>`

#### GET `/api/vehicles/:vehicleId`
Haal specifieke voertuigdetails op.

**Headers:**
- `Authorization: Bearer <jwt_token>`

### Battery SoH Data (Vereist Actief Abonnement)

#### POST `/api/battery-soh/sync`
Upload batterij SoH meting van mobiele app. **Vereist actief abonnement.**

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
Query historische batterij SoH metingen. **Vereist actief abonnement.**

**Headers:**
- `Authorization: Bearer <jwt_token>`

**Query Parameters:**
- `licensePlate` (optioneel) - Filter op kenteken
- `vehicleId` (optioneel) - Filter op voertuig
- `deviceId` (optioneel) - Filter op apparaat
- `startDate` (optioneel) - ISO 8601 datum string
- `endDate` (optioneel) - ISO 8601 datum string
- `limit` (optioneel) - Aantal records (standaard: 100, max: 1000)
- `offset` (optioneel) - Paginatie offset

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
Haal batterij SoH meetgeschiedenis over tijd op voor een voertuig. **Vereist actief abonnement.**

**Headers:**
- `Authorization: Bearer <jwt_token>`

**Query Parameters:**
- `licensePlate` (vereist) - Kenteken om te volgen
- `startDate` (optioneel) - ISO 8601 datum string
- `endDate` (optioneel) - ISO 8601 datum string
- `groupBy` (optioneel) - "day", "week", "month" (standaard: "day")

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
Haal batterijgezondheidssamenvatting op voor een voertuig op basis van alle metingen. **Vereist actief abonnement.**

**Headers:**
- `Authorization: Bearer <jwt_token>`

**Query Parameters:**
- `licensePlate` (vereist) - Kenteken om samen te vatten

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
    "sohDecline": -2.5  // Percentage afname over tracking periode
  }
}
```

## Authenticatie & Beveiliging

### JWT Token Structuur
- **Access Token:** Kortlevend (15 minuten - 1 uur)
- **Refresh Token:** Langlevend (7-30 dagen)
- **Token Payload:**
  ```json
  {
    "userId": "uuid",
    "email": "user@example.com",
    "iat": 1234567890,
    "exp": 1234571490
  }
  ```

### Beveiligingsoverwegingen
- Wachtwoord hashing met bcrypt (salt rounds: 10-12)
- Alleen HTTPS in productie
- Rate limiting op authenticatie en betaling endpoints
- CORS configuratie voor mobiele app domeinen
- Input validatie en sanitatie
- SQL injectie preventie (gebruik geparametriseerde queries)
- XSS bescherming
- Helmet.js voor beveiligingsheaders
- **Abonnement Toegangscontrole:** Alle batterij SoH endpoints vereisen actief abonnement middleware
- **Betalingsbeveiliging:** Sla nooit volledige creditcardnummers op. Gebruik betalingsverwerker tokens (Stripe)
- **Webhook Beveiliging:** Verifieer webhook signatures van betalingsverwerker
- **Kenteken Privacy:** Overweeg encryptie voor kentekendata indien vereist door regelgeving

## Data Synchronisatiestrategie

### Conflict Oplossing
- Gebruik timestamps om meest recente data te bepalen
- Sta mobiele app toe om sync strategie te specificeren (merge, replace, skip)
- Behandel duplicaat data netjes
- Ondersteun incrementele sync met laatste sync timestamp

### Offline Ondersteuning
- Mobiele app slaat data lokaal op wanneer offline
- Batch upload wanneer verbinding hersteld
- Volg sync status per datapunt
- Behandel gedeeltelijke sync fouten

### Data Validatie
- Valideer alle inkomende data tegen schema's
- Controleer databereiken (bijv. SoH 0-100%, SOC 0-100%, spanning > 0)
- Valideer kentekenformaat
- Sanitiseer alle string inputs
- Valideer dat timestamps niet in de toekomst zijn

### Abonnement Toegangscontrole
- Alle batterij SoH data endpoints vereisen actief abonnement
- Middleware controleert abonnementsstatus voordat requests worden verwerkt
- Retourneer passende fout (403 Forbidden) indien abonnement verlopen
- Sta data upload toe maar beperk data ophalen indien abonnement inactief

## Foutafhandeling

### Standaard Fout Response Formaat
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Mens-leesbare foutmelding",
    "details": {}
  }
}
```

### Veelvoorkomende Foutcodes
- `AUTH_REQUIRED` - Authenticatie vereist
- `AUTH_INVALID` - Ongeldige inloggegevens
- `AUTH_EXPIRED` - Token verlopen
- `SUBSCRIPTION_REQUIRED` - Actief abonnement vereist
- `SUBSCRIPTION_EXPIRED` - Abonnement is verlopen
- `PAYMENT_FAILED` - Betalingsverwerking mislukt
- `VALIDATION_ERROR` - Input validatie mislukt
- `NOT_FOUND` - Resource niet gevonden
- `DUPLICATE_ENTRY` - Resource bestaat al
- `RATE_LIMIT_EXCEEDED` - Te veel requests
- `SERVER_ERROR` - Interne serverfout

## Ontwikkelings Setup

### Vereisten
- Node.js v18 of hoger
- PostgreSQL database (zie `../database/README.md`)
- npm of yarn

### Installatie

1. Installeer dependencies:
```bash
npm install
```

2. Stel omgevingsvariabelen in:
```bash
cp .env.example .env
```

3. Configureer `.env`:
```env
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://user:password@localhost:5432/ev_battery_soh
JWT_SECRET=your-secret-key-here
JWT_REFRESH_SECRET=your-refresh-secret-key-here
JWT_EXPIRES_IN=1h
JWT_REFRESH_EXPIRES_IN=7d
CORS_ORIGIN=http://localhost:3000

# Stripe Configuratie
STRIPE_SECRET_KEY=sk_test_xxxxx
STRIPE_PUBLISHABLE_KEY=pk_test_xxxxx
STRIPE_WEBHOOK_SECRET=whsec_xxxxx
STRIPE_PRICE_ID_MONTHLY=price_xxxxx
STRIPE_PRICE_ID_ANNUAL=price_xxxxx
```

4. Voer database migraties uit (indien gebruik van Prisma/TypeORM):
```bash
npm run migrate
```

5. Start ontwikkelingsserver:
```bash
npm run dev
```

### Scripts
- `npm run dev` - Start ontwikkelingsserver met hot reload
- `npm run build` - Build TypeScript naar JavaScript
- `npm start` - Start productieserver
- `npm test` - Voer tests uit
- `npm run lint` - Voer linter uit
- `npm run migrate` - Voer database migraties uit

## Testen

### Test Structuur
- Unit tests voor services en utilities
- Integratietests voor API endpoints
- Database tests met test database
- Authenticatie flow tests

### Test Tools
- Jest of Mocha voor test framework
- Supertest voor API testen
- Test database setup/teardown

## Deployment

### Productie Overwegingen
- Gebruik omgevingsvariabelen voor alle configuratie
- Schakel HTTPS/TLS in
- Stel proper logging in (Winston, Pino)
- Implementeer monitoring en alerting
- Database verbindingspooling
- Rate limiting
- Caching strategie (Redis optioneel)
- Backup strategie voor database

### Aanbevolen Hosting
- Heroku
- AWS (EC2, ECS, Lambda)
- Google Cloud Platform
- DigitalOcean
- Railway
- Render

## Prestatie Optimalisatie

### Database
- Indexeer veelgebruikte query kolommen (timestamp, vehicleId, deviceId)
- Gebruik database verbindingspooling
- Implementeer paginatie voor grote datasets
- Overweeg partitioning voor time-series data

### API
- Implementeer response caching waar passend
- Gebruik compressie middleware
- Optimaliseer JSON payload groottes
- Batch operaties waar mogelijk

## Toekomstige Verbeteringen

- Real-time data streaming (WebSockets)
- Data export (CSV, JSON, PDF rapporten)
- Geavanceerde batterijgezondheid analytics en inzichten
- Batterij degradatie voorspellingen met ML
- Push notificaties voor significante SoH veranderingen
- OTA firmware update coördinatie
- Data visualisatie API endpoints
- Derde partij integraties (garantie tracking, doorverkoopwaarde schatting)
- Jaarlijks abonnementsplan optie
- Familie/gedeelde voertuigplannen
- Batterijgezondheidsrapporten en aanbevelingen

## Bronnen

- [Express.js Documentatie](https://expressjs.com/)
- [TypeScript Documentatie](https://www.typescriptlang.org/)
- [PostgreSQL Documentatie](https://www.postgresql.org/docs/)
- [JWT Best Practices](https://datatracker.ietf.org/doc/html/rfc8725)
- [Node.js Security Best Practices](https://nodejs.org/en/docs/guides/security/)
