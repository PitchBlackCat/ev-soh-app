# CAN Bus Protocollen voor EV Batterij Data Toegang

## Overzicht

Dit document beschrijft fabrikant-specifieke CAN bus protocollen en methoden voor toegang tot EV batterijdata via OBD2 en directe CAN bus verbindingen.

## Standaard OBD2 Beperkingen

### Standaard PIDs
- **Focus:** Motor/emissie diagnostiek (niet van toepassing op EV's)
- **Batterijdata:** Zeer beperkt, voornamelijk 12V accessoire batterij
- **EV Tractiebatterij:** Niet gedekt door standaard OBD2 PIDs

### ISO 15765-4 (CAN-gebaseerde OBD2)
- **Protocol:** Standaard CAN-gebaseerd OBD2 protocol
- **Beperking:** Bevat geen EV batterijparameters
- **Gebruik:** Basis voertuigcommunicatie, maar niet voor batterijdata

## Fabrikant-Specifieke Protocollen

### Nissan Leaf Protocol

**Toegangsmethode:** OBD2 poort via ELM327 adapter

**CAN Bus Details:**
- **Primaire CAN Bus:** High-speed CAN (500 kbps)
- **Batterijdata Locatie:** Battery Energy Control Module (BECM)
- **Protocol:** Nissan propriëtaire CAN berichten

**Bekende PIDs/Berichten:**
- **SOC (State of Charge):** Beschikbaar via fabrikant-specifieke PID
- **SOH (State of Health):** 12-bar gauge data toegankelijk
- **Batterijcapaciteit:** Beschikbaar in Ah
- **Celspanningen:** Individuele celspanningdata
- **Batterijtemperatuur:** Pack en celtemperaturen
- **Stroom:** Laad/ontlaadstroom

**Reverse Engineering Status:**
- ✅ **Goed Gedocumenteerd** - Leaf Spy app heeft veel PIDs reverse-engineered
- **Referentie:** Leaf Spy Pro app en community documentatie
- **CAN ID's:** Gedocumenteerd in Leaf Spy community forums

**Implementatie Notities:**
- ELM327 adapter kan meeste batterijdata benaderen
- Enkele geavanceerde data vereist mogelijk directe CAN bus toegang
- Meerdere CAN bussen mogelijk nodig om te monitoren

### Chevy Bolt Protocol

**Toegangsmethode:** OBD2 poort met GM diagnostische protocollen

**CAN Bus Details:**
- **Protocol:** GM UDS (Unified Diagnostic Services)
- **Batterijdata Locatie:** Battery Energy Control Module (BECM)
- **CAN Snelheid:** 500 kbps (high-speed CAN)

**Bekende PIDs/Berichten:**
- **SOC:** Beschikbaar via GM-specifieke PIDs
- **Batterijspanning:** Pack spanning toegankelijk
- **Batterijstroom:** Laad/ontlaadstroom
- **Batterijtemperatuur:** Pack temperatuur
- **Celspanningen:** Mogelijk toegankelijk (verschilt per modeljaar)

**Reverse Engineering Status:**
- ⚠️ **Matig Gedocumenteerd** - Enkele PIDs bekend, minder dan Leaf
- **Referentie:** GM diagnostische tool documentatie, community forums

**Implementatie Notities:**
- Vereist UDS protocol ondersteuning
- Mogelijk verbeterde OBD2 adapter nodig (niet basis ELM327)
- Enkele data vereist mogelijk GM Tech2 of vergelijkbare tools

### Tesla Protocol

**Toegangsmethode:** Beperkte OBD2, voornamelijk directe CAN bus

**CAN Bus Details:**
- **Meerdere CAN Bussen:** Body CAN, Powertrain CAN, Chassis CAN
- **Batterijdata Locatie:** Battery Management System (BMS) op Powertrain CAN
- **Protocol:** Tesla propriëtair protocol

**Bekende PIDs/Berichten:**
- **SOC:** Beschikbaar via propriëtaire berichten
- **Batterijspanning:** Pack spanning toegankelijk
- **Batterijstroom:** Laad/ontlaadstroom
- **Batterijtemperatuur:** Pack en celtemperaturen
- **Celspanningen:** Individuele celdata (indien toegankelijk)

**Reverse Engineering Status:**
- ⚠️ **Gedeeltelijk Gedocumenteerd** - Scan My Tesla heeft enkele berichten reverse-engineered
- **Referentie:** Scan My Tesla app, TeslaCAN project
- **Uitdaging:** Vereist directe CAN bus toegang, niet alleen OBD2

**Implementatie Notities:**
- **OBD2 Poort:** Beperkte toegang, biedt mogelijk geen batterijdata
- **Directe CAN Toegang:** Vereist voor uitgebreide data
- **Hardware:** Mogelijk extra CAN bus adapter nodig
- **Complexiteit:** Meest uitdagend om te implementeren

### Hyundai/Kia Protocol

**Toegangsmethode:** OBD2 poort met Hyundai/Kia diagnostische protocollen

**CAN Bus Details:**
- **Protocol:** Hyundai/Kia propriëtaire UDS variant
- **Batterijdata Locatie:** Battery Management System (BMS)
- **CAN Snelheid:** 500 kbps

**Bekende PIDs/Berichten:**
- **SOC:** Beschikbaar via fabrikant PIDs
- **Batterijspanning:** Pack spanning toegankelijk
- **Batterijstroom:** Laad/ontlaadstroom
- **Batterijtemperatuur:** Pack temperatuur
- **SOH:** Sommige modellen tonen via fabrieks scan tools

**Reverse Engineering Status:**
- ⚠️ **Beperkte Documentatie** - Enkele community inspanningen
- **Referentie:** Hyundai/Kia diagnostische tool documentatie

**Implementatie Notities:**
- Vereist UDS protocol ondersteuning
- Mogelijk fabrikant-specifieke diagnostische tools nodig voor volledige toegang
- Verschilt aanzienlijk per modeljaar

## CAN Bus Architectuur in EV's

### Meerdere CAN Bussen

De meeste EV's hebben meerdere CAN bussen:

1. **Body CAN Bus**
   - Voertuig body systemen
   - Klimaatregeling, deuren, ramen
   - Meestal lagere snelheid (125 kbps)

2. **Powertrain CAN Bus**
   - Motorregeling
   - Battery Management System (BMS)
   - High-speed (500 kbps)
   - **Primaire bron voor batterijdata**

3. **Chassis CAN Bus**
   - Remmen, stuurinrichting, ophanging
   - Veiligheidssystemen
   - High-speed (500 kbps)

4. **Infotainment CAN Bus**
   - Entertainment systemen
   - Display data
   - Mogelijk enkele batterij display data

### OBD2 Poort Toegang

**Standaard OBD2 Poort:**
- Meestal verbonden met Body CAN of gateway
- Mogelijk beperkte toegang tot Powertrain CAN
- Gateway kan berichten filteren/vertalen

**Directe CAN Toegang:**
- Vereist fysieke verbinding met specifieke CAN bus
- Omzeilt OBD2 gateway beperkingen
- Meer uitgebreide data toegang
- **Mogelijk extra hardware vereist**

## Implementatiestrategie

### Fase 1: OBD2 Poort Toegang
1. Start met OBD2 poort (standaard verbinding)
2. Test welke data toegankelijk is
3. Gebruik ELM327 of vergelijkbare adapter
4. Documenteer toegankelijke PIDs/berichten

### Fase 2: Verbeterde OBD2 Toegang
1. Gebruik verbeterde OBD2 adapters (ondersteuning UDS, etc.)
2. Toegang tot fabrikant-specifieke PIDs
3. Test met doelvoertuigen (Leaf, Bolt)

### Fase 3: Directe CAN Bus Toegang (indien nodig)
1. Identificeer welke CAN bus batterijdata heeft
2. Voeg directe CAN bus verbindingshardware toe
3. Monitor meerdere CAN bussen gelijktijdig
4. Parse propriëtaire berichtformaten

## Hardware Vereisten

### Basis OBD2 Toegang
- **ELM327 Adapter:** Basis OBD2 naar UART/Bluetooth
- **Beperking:** Ondersteunt mogelijk niet alle fabrikantprotocollen
- **Kosten:** $10-30

### Verbeterde OBD2 Toegang
- **Verbeterde ELM327:** Ondersteunt UDS en uitgebreide protocollen
- **OBDLink:** Professionele OBD2 adapter
- **Kosten:** $50-200

### Directe CAN Bus Toegang
- **CAN Bus Adapter:** Directe verbinding met voertuig CAN bus
- **Multi-CAN Adapter:** Monitor meerdere CAN bussen
- **Extra Hardware:** Mogelijk CAN bus tap/connector nodig
- **Kosten:** $50-300+

## Protocol Implementatie

### UDS (Unified Diagnostic Services)
- **Standaard:** ISO 14229
- **Gebruik:** Moderne voertuigdiagnostiek
- **Ondersteuning:** Vereist voor veel fabrikant-specifieke PIDs
- **Implementatie:** Complexer dan basis OBD2

### ISO-TP (ISO 15765-2)
- **Standaard:** Transport protocol voor CAN
- **Gebruik:** Multi-frame berichttransmissie
- **Ondersteuning:** Vereist voor uitgebreide dataverzoeken

### Fabrikant-Specifieke Protocollen
- **Nissan:** Propriëtaire CAN berichten
- **GM:** UDS-gebaseerd met GM extensies
- **Tesla:** Volledig propriëtair protocol
- **Uitdaging:** Vereist reverse engineering of documentatie

## Berichtformaat Voorbeelden

### Standaard OBD2 Verzoek
```
CAN ID: 0x7DF (broadcast)
Data: [0x02, 0x10, 0x03, 0x00, 0x00, 0x00, 0x00, 0x00]
- 0x02: Lengte
- 0x10: Mode (toon huidige data)
- 0x03: PID (brandstofsysteem status)
```

### Fabrikant-Specifiek Verzoek (Voorbeeld)
```
CAN ID: 0x7E0 (ECU adres)
Data: [0x03, 0x22, 0xXX, 0xXX, 0x00, 0x00, 0x00, 0x00]
- 0x03: Lengte
- 0x22: UDS Read Data By Identifier
- 0xXX, 0xXX: Data identifier (fabrikant-specifiek)
```

## Dataverzamelingsstrategie

### Real-Time Monitoring
- Monitor continu CAN bus voor batterij-gerelateerde berichten
- Filter berichten op CAN ID
- Parse berichtdata volgens protocol
- Sla relevante parameters op

### Periodieke Queries
- Verstuur diagnostische verzoeken met intervallen
- Verzoek specifieke PIDs/berichten
- Parse antwoorden
- Minder bandbreedte-intensief dan continue monitoring

### Hybride Aanpak
- Monitor voor broadcast berichten (real-time)
- Query periodiek voor specifieke data
- Combineer beide methoden voor uitgebreide data

## Veiligheid en Veiligheids Overwegingen

### Alleen-Lezen Toegang
- **Kritisch:** Apparaat moet alleen-lezen zijn
- **Geen Schrijfbewerkingen:** Verstuur nooit commando's die voertuiggedrag wijzigen
- **Veiligheid:** Zorg voor geen interferentie met voertuigveiligheidssystemen

### Berichtfiltering
- Monitor/verzoek alleen batterij-gerelateerde data
- Negeer veiligheidskritieke berichten
- Verstoor normale voertuigwerking niet

### Foutafhandeling
- Behandel communicatiefouten netjes
- Probeer mislukte verzoeken niet excessief opnieuw
- Log fouten voor debugging

## Documentatiebronnen

### Community Bronnen
- **Leaf Spy Forums:** Nissan Leaf protocol documentatie
- **TeslaCAN Project:** Tesla CAN bus reverse engineering
- **Open Vehicle Initiative:** Open-source EV diagnostische tools
- **EV Communities:** Verschillende forums met protocolinformatie

### Officiële Bronnen
- **ISO Standaarden:** ISO 15765, ISO 14229 (UDS)
- **SAE Standaarden:** SAE J1979 (OBD2)
- **Fabrikant Documentatie:** Beperkte publieke beschikbaarheid

## Volgende Stappen

1. **Kies Doelvoertuig:** Start met Nissan Leaf (beste gedocumenteerd)
2. **Verkrijg Hardware:** ELM327 adapter of verbeterde OBD2 adapter
3. **Test Data Toegang:** Verbind met voertuig en test wat toegankelijk is
4. **Documenteer Berichten:** Log en documenteer CAN berichten
5. **Reverse Engineer:** Identificeer berichtformaten en datalocaties
6. **Implementeer Parser:** Maak firmware om batterijdata te parsen
7. **Breid uit naar Andere Modellen:** Herhaal proces voor andere voertuigen

