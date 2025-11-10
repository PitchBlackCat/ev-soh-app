# EV Batterij SoH Mobiele App

Deze map zal de mobiele applicatie bevatten die via Bluetooth verbindt met het ESP32-apparaat om EV-batterij State of Health (SoH) metingen uit te voeren.

## Overzicht

De mobiele app is de primaire interface voor monteurs en autoverkopers om:
- **Registreren en inloggen** - Gebruikersaccountbeheer voor professionals
- **Abonneren** - Maandelijks abonnement betaalmuur om toegang te krijgen tot batterij SoH-functies
- **Verbinden met apparaat** - Verbind met ESP32-apparaat via Bluetooth wanneer aangesloten op EV
- **Metingen uitvoeren** - Verzamel batterij SoH-gegevens en metrieken voor een voertuig
- **Metingen loggen** - Registreer metingen met kentekenidentificatie
- **Geschiedenis bekijken** - Toegang tot historische batterijmetingen voor een voertuig per kenteken
- **Beslissingen nemen** - Monteurs kunnen batterijwissels aanbevelen, verkopers kunnen batterijwaarde beoordelen
- **Synchroniseren naar cloud** - Back-up meetgegevens naar cloud voor toegang op meerdere apparaten
- **Rapporten genereren** - Maak batterijgezondheidsrapporten voor klanten of records

## Platformopties

De app kan worden ontwikkeld met:

### Optie 1: React Native (Cross-platform)
- Eén codebase voor iOS en Android
- Goede Bluetooth-ondersteuning via `react-native-ble-manager`
- Google Maps-integratie via `react-native-maps`
- Grote gemeenschap en ecosysteem

### Optie 2: Flutter (Cross-platform)
- Eén codebase voor iOS en Android
- Bluetooth-ondersteuning via `flutter_blue`
- Google Maps-integratie via `google_maps_flutter`
- Modern UI-framework

### Optie 3: Native Ontwikkeling
- **iOS:** Swift met CoreBluetooth
- **Android:** Kotlin/Java met Bluetooth API
- Beste prestaties en platformintegratie
- Vereist aparte codebases

## Belangrijkste Functies om te Implementeren

### Authenticatie & Abonnement
- Gebruikersregistratie en inloggen
- E-mailverificatie
- Wachtwoordresetfunctionaliteit
- Abonnementsbeheer (maandelijkse plannen)
- Betalingsverwerking integratie (Stripe)
- Abonnementsstatuscontrole
- Betaalmuur handhaving (beperk toegang tot batterij SoH-functies zonder actief abonnement)

### Bluetooth-communicatie
- Apparaatdetectie en koppelen
- Commando/antwoordprotocol voor batterijgegevensverzoeken
- Real-time batterij SoH-gegevensstreaming
- Historische gegevensophaling uit apparaat
- Foutafhandeling en herverbindingslogica

### Batterij SoH-meting
- Real-time batterij State of Health (SoH) percentageweergave
- Batterijparametersweergave (SOC, spanning, stroom, temperatuur)
- Celspanningsmonitoring (min, max, gem, stddev)
- Capaciteitsmetrieken (resterend, origineel, vervalpercentage)
- Interne weerstandsmonitoring
- Laadcyclus tracking
- Laad/ontlaadrendementsmetrieken
- Snelle meetworkflow - verbinden, meten, loggen

### Gegevensvisualisatie
- Real-time batterijgezondheidsmeetweergave
- Historische meetgrafieken (per kenteken voor voertuiggeschiedenis)
- Batterijcapaciteitsvervalvisualisatie
- Celbalansindicatoren
- Temperatuurmonitoringgrafieken
- Meetvergelijking - vergelijk huidige vs. vorige metingen

### Gegevensbeheer
- Lokale opslag van batterij SoH-metingen
- Kenteken-gebaseerde voertuigidentificatie voor metingen
- Meetlogboek met timestamp en voertuiginformatie
- Gegevenssynchronisatie naar cloud (vereist actief abonnement)
- Gegevensexport (CSV, JSON, PDF-rapporten)
- Gegevensfiltering en zoeken per kenteken
- Batterijgezondheidssamenvattingen en rapporten
- Beslissingsondersteuning - batterijwissel aanbevelingen, waarde-inschatting

## Communicatieprotocol

De app communiceert met het ESP32-apparaat met behulp van een aangepast Bluetooth-protocol:

### Commando's (App → Apparaat)
- `READ_BATTERY_SOH` - Verzoek huidige batterij SoH-gegevens
- `READ_BATTERY_PARAMS` - Verzoek batterijparameters (SOC, spanning, stroom, temperatuur)
- `READ_CELL_VOLTAGES` - Verzoek individuele celspanningsgegevens
- `GET_HISTORY` - Verzoek historische batterij SoH-gegevens uit SD-kaart
- `GET_CAPACITY_DATA` - Verzoek capaciteits- en vervalmetrieken
- `GET_RESISTANCE_DATA` - Verzoek interne weerstandsgegevens

### Antwoorden (Apparaat → App)
- `BATTERY_SOH_RESPONSE <soh>,<method>` - SoH-percentage en berekeningsmethode
- `BATTERY_PARAMS_RESPONSE <soc>,<voltage>,<current>,<temp>` - Batterijparameters
- `CELL_VOLTAGES_RESPONSE <min>,<max>,<avg>,<stddev>` - Celspanningsstatistieken
- `HISTORY_DATA <data>` - Historische batterijgegevenschunk
- `STATUS <status>` - Apparaatstatusupdates

## Gegevensstructuur

### Real-time Batterij SoH-gegevens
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

### Voertuiginformatie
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

### Abonnementsstatus
```json
{
  "status": "active",
  "planType": "monthly",
  "currentPeriodEnd": "2024-02-01T00:00:00Z",
  "hasAccess": true
}
```

## Abonnement & Betalingsstroom

### Abonnementsbeheer
- Toon huidige abonnementsstatus
- Toon abonnementsvervaldatum
- Behandel abonnementsvernieuwing
- Annuleer abonnement (annuleert aan einde periode)
- Heractiveer geannuleerd abonnement
- Betaalmethodebeheer

### Betaalmuur Implementatie
- Controleer abonnementsstatus bij app-start
- Beperk toegang tot batterij SoH-functies zonder actief abonnement
- Toon abonnementsprompt bij toegang tot beperkte functies
- Sta registratie/inloggen toe zonder abonnement
- Toon abonnementsvoordelen en prijzen

### Betalingsintegratie
- Stripe (of vergelijkbaar) betalingsverwerking
- Veilige betaalmethode-invoer
- Betalingsbevestiging en bonnen
- Behandel betalingsfouten elegant
- Webhook-afhandeling voor abonnementsupdates

## Ontwikkelingssetup

### Vereisten
- Node.js (voor React Native) of Flutter SDK
- Android Studio / Xcode voor native ontwikkeling
- Google Maps API-sleutel
- Bluetooth-machtigingsconfiguratie

### Aan de Slag
1. Kies ontwikkelingsplatform
2. Stel projectstructuur in
3. Configureer Bluetooth-machtigingen
4. Implementeer apparaatdetectie
5. Ontwikkel communicatieprotocol
6. Integreer Google Maps
7. Bouw UI-componenten

## Testen

- Test met ESP32-apparaat in EV
- Verifieer Bluetooth-verbindingsstabiliteit
- Test abonnementsstroom en betaalmuur handhaving
- Valideer betalingsverwerking
- Test gegevenssynchronisatie met cloud
- Valideer kentekentracking in de loop van de tijd
- Test batterij SoH-gegevensnauwkeurigheid
- Prestatie testen met grote historische datasets
- Test offline modus en gegevenssynchronisatie

## Toekomstige Verbeteringen

- Jaarlijks abonnementsplan optie
- Batterijgezondheidsvoorspellingen en waarschuwingen
- Multi-voertuigondersteuning met familieplannen
- Batterijgezondheidsvergelijkingsfuncties
- Geavanceerde analyses en ML-gebaseerde inzichten
- Widget-ondersteuning voor snelle batterijstatistieken
- Apple Watch / Wear OS-ondersteuning
- Pushmeldingen voor significante SoH-wijzigingen
- Batterijgarantietracking
- Herverkoopwaarde-inschatting op basis van batterijgezondheid

## Bronnen

- React Native: https://reactnative.dev/
- Flutter: https://flutter.dev/
- Google Maps API: https://developers.google.com/maps
- Bluetooth Low Energy: Platform-specifieke documentatie

