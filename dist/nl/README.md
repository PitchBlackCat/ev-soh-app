# EV Batterij SoH Diagnostisch Gereedschap

Een draagbaar EV-batterij State of Health (SoH) diagnostisch systeem bestaande uit een ESP32-gebaseerd apparaat dat in de OBD2-poort van een EV wordt aangesloten en een mobiele app voor het nemen van batterijgezondheidsmetingen en het nemen van geïnformeerde beslissingen.

## Projectoverzicht

Dit project stelt monteurs en autoverkopers in staat om:
- **Batterijmetingen uitvoeren** - Sluit het apparaat aan om snel de EV-batterij State of Health (SoH) te beoordelen
- **Geïnformeerde beslissingen nemen** - Monteurs kunnen batterijwissels aanbevelen, verkopers kunnen de batterijwaarde inschatten
- **Metingen loggen** - Bewaar batterijgezondheidsgegevens met kentekenidentificatie voor administratie
- **Voertuiggeschiedenis bijhouden** - Bekijk historische batterijmetingen voor een voertuig met behulp van kenteken
- **Cloudopslag** - Back-up van metingen naar de cloud voor toegang op meerdere apparaten (vereist abonnement)
- **Abonnement-gebaseerde toegang** - Maandelijks abonnement betaalmuur voor toegang tot batterij SoH-functies

Het systeem bestaat uit vier hoofdcomponenten:
1. **ESP32 Apparaat** - Draagbaar diagnostisch gereedschap dat in de OBD2-poort van een EV wordt aangesloten voor metingen op aanvraag
2. **Mobiele App** - Verbindt via Bluetooth om batterij SoH-gegevens weer te geven, beheert abonnementen, logt metingen
3. **Backend API** - Cloudservice voor gebruikersaccounts, abonnementsbeheer, betalingsverwerking en gegevensopslag
4. **PostgreSQL Database** - Slaat gebruikersinformatie, abonnement/betalingsgegevens, voertuiginformatie en batterij SoH-metingen op

## Projectstructuur

```
car-bat-info/
├── device/          # ESP32 hardware en firmware
│   └── README.md           # Apparaatdocumentatie
│
├── app/            # Mobiele applicatie
│   └── README.md           # App-documentatie
│
├── backend/        # Backend API-server
│   └── README.md           # Backend-architectuur en API-documentatie
│
├── database/       # Databaseschema en setup
│   └── README.md           # PostgreSQL database-ontwerp
│
└── README.md       # Dit bestand
```

## Snelstart

### Apparaat Setup
1. Lees de [Apparaat README](device/README.md) voor volledige apparaatdocumentatie
2. Bekijk [`device/BOM.md`](device/BOM.md) om componenten te bestellen
3. Volg [`device/PIN_ASSIGNMENTS.md`](device/PIN_ASSIGNMENTS.md) voor hardwaremontage
4. Controleer [`device/IMPLEMENTATION_SUMMARY.md`](device/IMPLEMENTATION_SUMMARY.md) voor implementatiedetails
5. Ontwikkel firmware met Arduino IDE met ESP32 board-pakket

### App-ontwikkeling
1. Lees de [App README](app/README.md) voor volledige app-documentatie
2. Kies ontwikkelingsplatform (React Native, Flutter of Native)
3. Stel Bluetooth-communicatie met het apparaat in
4. Implementeer abonnementsbeheer en betalingsverwerking

### Backend Setup
1. Lees de [Backend README](backend/README.md) voor volledige backend-documentatie
2. Lees de [Database README](database/README.md) voor databaseschema en setup
3. Stel PostgreSQL-database in
4. Configureer omgevingsvariabelen (inclusief Stripe-sleutels)
5. Start de server

## Belangrijkste Functies

### Apparaatfuncties
- ✅ Draagbaar diagnostisch gereedschap - sluit aan wanneer nodig, geen permanente installatie
- ✅ OBD2/CAN-buscommunicatie voor EV-batterijgegevens toegang
- ✅ Batterijparameterverzameling (SOC, spanning, stroom, temperatuur, celspanningen)
- ✅ Batterij State of Health (SoH) schatting met behulp van meerdere algoritmen
- ✅ MicroSD-kaart gegevenslogboek voor meetrecords
- ✅ Bluetooth-communicatie met mobiele app
- ✅ Snelle meetmogelijkheid - beoordeel batterijgezondheid in minuten

### App-functies
- ✅ Gebruikersregistratie en inloggen (voor monteurs en autoverkopers)
- ✅ Maandelijks abonnementsbeheer en betalingsverwerking
- ✅ Betaalmuur handhaving (abonnement vereist voor batterij SoH-functies)
- ✅ Bluetooth-apparaatverbinding
- ✅ Real-time batterij SoH-meetweergave
- ✅ Batterijgezondheidsmetrieken (SOC, spanning, stroom, temperatuur, celbalans)
- ✅ Meetlogboek met kentekenidentificatie
- ✅ Historische batterijmetingen (bijgehouden per kenteken voor voertuiggeschiedenis)
- ✅ Beslissingsondersteuning - batterijwissel aanbevelingen, waarde-inschatting
- ✅ Gegevensexportmogelijkheden (CSV, JSON, PDF-rapporten)
- ✅ Cloudgegevenssynchronisatie (vereist actief abonnement)
- ✅ Offline modus met lokale opslag
- ✅ Batterijgezondheidssamenvattingen en rapporten

### Backend-functies
- ✅ Gebruikersregistratie en authenticatie (JWT)
- ✅ Abonnementsbeheer (maandelijkse plannen)
- ✅ Betalingsverwerking integratie (Stripe)
- ✅ Apparaat- en voertuigbeheer
- ✅ Batterij SoH-gegevensopslag en -ophaling (abonnement-beveiligd)
- ✅ Kenteken-gebaseerde tracking voor langetermijn batterijgezondheidsmonitoring
- ✅ Batterijgezondheidsstatistieken en analyses
- ✅ RESTful API-endpoints met abonnementstoegangscontrole

## Voeding

**Het apparaat wordt direct gevoed vanuit de OBD2-poort** - Geen externe batterij nodig!

- OBD2 Pin 16 levert 12V voeding (500mA-1A typisch)
- Spanningsregelaar zet om naar 3.3V voor ESP32
- Draagbaar ontwerp - sluit aan wanneer nodig, koppel los wanneer klaar
- Geen stroombeheer nodig omdat het apparaat alleen tijdens metingen wordt gebruikt

## Geschatte Kosten

- **Apparaat:** $30-70 (afhankelijk van bouwtype)
- **App:** Gratis (open source ontwikkeling)
- **Backend Hosting:** $5-20/maand (afhankelijk van gebruik en provider)
- **Database:** Inbegrepen bij backend hosting of $5-15/maand standalone
- **Betalingsverwerking:** Stripe-kosten (typisch 2.9% + $0.30 per transactie)
- **Totale Hardware:** $30-70 voor compleet systeem
- **Abonnement:** Maandelijks abonnementsgeld (ingesteld door projecteigenaar)

## Documentatie

### Belangrijkste Documentatiebestanden

- **[Apparaat README](device/README.md)** - Volledige apparaatdocumentatie, hardware setup en firmware ontwikkelingsgids
- **[App README](app/README.md)** - Mobiele app-architectuur, functies en ontwikkelingsgids
- **[Backend README](backend/README.md)** - Backend API-architectuur, endpoints, abonnementsbeheer en setupgids
- **[Database README](database/README.md)** - PostgreSQL databaseschema-ontwerp, tabellen en setup-instructies

### Aanvullende Apparaatdocumentatie

- [`device/BOM.md`](device/BOM.md) - Volledige materialenlijst met onderdeelnummers
- [`device/PIN_ASSIGNMENTS.md`](device/PIN_ASSIGNMENTS.md) - Geverifieerde GPIO pin-configuratie
- [`device/IMPLEMENTATION_SUMMARY.md`](device/IMPLEMENTATION_SUMMARY.md) - Implementatiesamenvatting en details
- [`device/EV_MODELS_RESEARCH.md`](device/EV_MODELS_RESEARCH.md) - EV-modellen onderzoek en compatibiliteit
- [`device/CAN_PROTOCOLS_RESEARCH.md`](device/CAN_PROTOCOLS_RESEARCH.md) - CAN-busprotocollen onderzoek
- [`device/SOH_PARAMETERS.md`](device/SOH_PARAMETERS.md) - Batterij SoH-schattingsparameters
- [`device/SOH_ALGORITHMS.md`](device/SOH_ALGORITHMS.md) - Batterij SoH-schattingsalgoritmen
- [`.mdc/context.mdc`](.mdc/context.mdc) - Technisch onderzoek context en specificaties

## Technologiestack

### Apparaat
- **Microcontroller:** ESP32-WROOM-32E
- **Programmeren:** Arduino IDE
- **Communicatie:** Bluetooth Classic/BLE
- **Opslag:** MicroSD-kaart (SPI)
- **OBD2 Interface:** CAN-bus via MCP2551/SN65HVD230
- **Batterijgegevens:** Fabrikant-specifieke CAN-protocollen (Nissan Leaf, Chevy Bolt, etc.)

### App
- **Platform:** React Native, Flutter of Native (iOS/Android)
- **Bluetooth:** Platform-specifieke BLE-bibliotheken
- **Opslag:** Lokale database (SQLite, Realm, etc.)
- **API:** RESTful API-client voor cloudsynchronisatie en abonnementsbeheer
- **Betaling:** Stripe SDK voor abonnement en betalingsverwerking

### Backend
- **Runtime:** Node.js
- **Framework:** Express.js
- **Taal:** TypeScript
- **Database:** PostgreSQL
- **Authenticatie:** JWT (JSON Web Tokens)
- **Betalingsverwerking:** Stripe
- **ORM:** Prisma, TypeORM of Knex.js

## Ontwikkelingsstatus

- [x] Hardware-onderzoek en BOM-creatie
- [x] Pin-toewijzingen en componentverificatie
- [x] Backend-architectuur en API-ontwerp
- [x] Databaseschema-ontwerp
- [ ] Hardwaremontage
- [ ] Firmware-ontwikkeling
- [ ] App-ontwikkeling
- [ ] Backend-implementatie
- [ ] Database setup en migraties
- [ ] Integratietests
- [ ] Voertuigtests

## Belangrijke Opmerkingen

### Veiligheid
- Test altijd op de werkbank met 12V-voeding voordat u het in klantvoertuigen gebruikt
- Voeg zekering (1A) en omgekeerde polariteitsbescherming toe
- Zorg voor juiste CAN-busafsluiting indien vereist
- Apparaat moet READ-ONLY zijn - stuur nooit commando's die voertuiggedrag wijzigen
- Test dat het apparaat veilig meerdere keren kan worden aangesloten/ontkoppeld

### Compatibiliteit
- Werkt met EV's die batterijgegevens via OBD2/CAN-bus leveren
- Beste compatibiliteit met Nissan Leaf, Chevy Bolt (goed gedocumenteerde protocollen)
- Tesla-voertuigen vereisen mogelijk directe CAN-bustoegang (niet alleen OBD2-poort)
- Kentekenidentificatie maakt het mogelijk om metingen voor hetzelfde voertuig in de loop van de tijd bij te houden
- Draagbaar ontwerp maakt het testen van meerdere voertuigen met één apparaat mogelijk
- Zie [Apparaat README](device/README.md) voor gedetailleerde compatibiliteitsinformatie

## Bijdragen

Dit is een persoonlijk project, maar suggesties en verbeteringen zijn welkom!

## Licentie

Dit project wordt as-is geleverd voor educatieve en ontwikkelingsdoeleinden.

## Gegevensstroom

De volledige gegevensstroom door het systeem:

1. **Monteur/Verkoper** sluit ESP32-apparaat aan op OBD2-poort van EV
2. **ESP32 Apparaat** verzamelt batterij SoH-gegevens via OBD2/CAN-bus en slaat meting lokaal op op MicroSD-kaart
3. **Mobiele App** verbindt via Bluetooth en ontvangt batterij SoH-meetgegevens
4. **Mobiele App** vereist actief abonnement om toegang te krijgen tot batterij SoH-functies (betaalmuur)
5. **Gebruiker** logt meting met kenteken voor voertuigidentificatie
6. **Mobiele App** slaat meting lokaal op en kan offline werken
7. **Mobiele App** synchroniseert meetgegevens naar **Backend API** wanneer online (vereist actief abonnement)
8. **Backend API** verifieert abonnementsstatus en slaat meting op in **PostgreSQL Database**
9. **Gebruiker** kan historische batterijmetingen voor een voertuig ophalen met behulp van kenteken (vereist actief abonnement)
10. **Gebruiker** neemt beslissingen op basis van batterijgezondheid - monteurs bevelen wissels aan, verkopers beoordelen waarde

## Bronnen

### Hardware & Firmware
- [ESP32 Documentatie](https://docs.espressif.com/projects/esp-idf/)
- [Arduino ESP32](https://github.com/espressif/arduino-esp32)
- [OBD2 Protocol](https://en.wikipedia.org/wiki/On-board_diagnostics)

### Backend & Database
- [Express.js Documentatie](https://expressjs.com/)
- [PostgreSQL Documentatie](https://www.postgresql.org/docs/)
- [Stripe Documentatie](https://stripe.com/docs)

### Mobiele Ontwikkeling
- [React Native](https://reactnative.dev/)
- [Flutter](https://flutter.dev/)
- Platform-specifieke Bluetooth-documentatie

## Ondersteuning

Voor vragen of problemen:
1. Controleer de belangrijkste documentatiebestanden:
   - [Apparaat README](device/README.md) voor hardware- en firmwarevragen
   - [App README](app/README.md) voor mobiele app-ontwikkelingsvragen
   - [Backend README](backend/README.md) voor API- en backendvragen
   - [Database README](database/README.md) voor databaseschema-vragen
2. Bekijk de technische context in [`.mdc/context.mdc`](.mdc/context.mdc)
3. Verifieer pin-toewijzingen in [`device/PIN_ASSIGNMENTS.md`](device/PIN_ASSIGNMENTS.md)

---

**Veel bouwplezier! 🚗📱**

