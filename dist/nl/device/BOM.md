# EV Batterij SOH Testapparaat - Gedetailleerde Materialenlijst

**Opmerking:** Deze BOM is voor een ESP32-gebaseerd apparaat dat in de OBD2-poort van een EV wordt aangesloten om de batterij State of Health (SOH) te schatten. De hardware is vergelijkbaar met een standaard OBD2-lezer maar richt zich op EV-batterijdiagnostiek.

## Stroomanalyse

**OBD2-poort Stroomcapaciteiten:**
- Pin 16 levert 12V-voeding (typisch 500mA-1A, varieert per voertuig)
- Stroom is beschikbaar zelfs wanneer voertuig uit staat (kan batterij leegtrekken)
- **Conclusie:** OBD2-poort KAN het apparaat voeden, maar stroombeheer is cruciaal

**Stroomvereisten:**
- ESP32: ~80-240mA actief, ~10µA diepe slaap
- CAN-transceiver: ~5-10mA
- MicroSD: ~15-50mA wanneer actief
- **Totaal actief:** ~100-300mA (ruim binnen OBD2-limieten)
- **Geen externe batterij nodig** - OBD2-voeding is voldoende met juist stroombeheer

## Gedetailleerde Materialenlijst

### 1. ESP32 Ontwikkelingsbord

**Aanbevolen:** ESP32-DevKitC-32E of ESP32-DevKitC-32UE

- **Onderdeelnummer:** ESP32-DevKitC-32E (of vergelijkbaar)
- **Functies:**
  - ESP32-WROOM-32E module (4MB flash)
  - Ingebouwde Bluetooth Classic & BLE
  - Ingebouwde Wi-Fi
  - USB-naar-Serial (CP2102 of CP2104) voor programmeren
  - Arduino IDE compatibel
  - OTA-update ondersteuning
- **Alternatief:** ESP32-DevKitC-32UE (8MB flash, meer opslag)
- **Prijsklasse:** $8-15
- **Leverancier:** SparkFun, Adafruit, AliExpress, Amazon
- **Productlinks:**
  - SparkFun: ESP32 Thing Plus
  - Adafruit: ESP32 Feather V2
  - Generiek: ESP32-DevKitC-32E (AliExpress/Amazon)

### 2. OBD2 Connector (Mannelijk, 16-pins)

**Aanbevolen:** Standaard OBD2 Mannelijke Connector met Kabel

- **Type:** OBD-II 16-pins mannelijke connector
- **Functies:**
  - Standaard SAE J1962 connector
  - Voorbedrade kabel (6-12 inch aanbevolen)
  - Alle 16 pinnen toegankelijk
- **Prijsklasse:** $3-8
- **Leverancier:** Amazon, AliExpress, automobielonderdelenleveranciers
- **Zoektermen:** "OBD2 male connector 16 pin cable"

### 3. CAN-bus Transceiver

**Aanbevolen:** MCP2551 CAN Transceiver Module

- **Onderdeelnummer:** MCP2551 (of SN65HVD230 als alternatief)
- **Type:** Module/breakout board (makkelijker dan naakte IC)
- **Functies:**
  - 5V tolerant (werkt met ESP32 3.3V logica)
  - High-speed CAN (tot 1Mbps)
  - Automobielkwaliteit
- **Alternatief:** SN65HVD230 (3.3V native, lager stroomverbruik)
- **Prijsklasse:** $2-5
- **Leverancier:** SparkFun, Adafruit, AliExpress
- **Productlinks:**
  - SparkFun: CAN Bus Transceiver Breakout - MCP2551
  - Generiek: MCP2551 CAN Transceiver Module (AliExpress)
- **Opmerking voor EV-batterijtesting:** Mogelijk toegang tot meerdere CAN-bussen nodig (Powertrain CAN voor batterijgegevens). Overweeg dubbele CAN-transceiver setup voor geavanceerde toepassingen.

### 3a. Verbeterde OBD2-adapter (Optioneel maar Aanbevolen)

**Voor Geavanceerde Voertuigondersteuning:**

- **Type:** Verbeterde ELM327 of OBDLink-adapter
- **Functies:**
  - Ondersteunt UDS (Unified Diagnostic Services)
  - Fabrikant-specifieke protocolondersteuning
  - Betere compatibiliteit met EV-batterijdiagnostiek
- **Alternatieven:**
  - OBDLink MX+ (professionele kwaliteit)
  - Verbeterde ELM327 met UDS-ondersteuning
- **Prijsklasse:** $50-200
- **Leverancier:** OBDLink, Amazon, automobiel diagnostische leveranciers
- **Opmerking:** Basis ELM327 kan werken voor Nissan Leaf, maar verbeterde adapter aanbevolen voor Chevy Bolt en andere voertuigen die UDS-protocol vereisen

### 4. Spanningsregelaar (12V naar 3.3V)

**Aanbevolen:** LM2596S DC-DC Buck Converter Module

- **Onderdeelnummer:** LM2596S-3.3V module
- **Specificaties:**
  - Input: 7-40V DC
  - Output: 3.3V (instelbare module, ingesteld op 3.3V)
  - Stroom: Tot 3A (meer dan genoeg)
  - Rendement: ~80-90%
- **Alternatief:** AMS1117-3.3 (lineair, minder efficiënt maar eenvoudiger)
- **Prijsklasse:** $1-3
- **Leverancier:** Amazon, AliExpress, eBay
- **Zoektermen:** "LM2596 buck converter 3.3V module"

### 5. MicroSD-kaartmodule

**Aanbevolen:** MicroSD-kaart Adapter Module (SPI-interface)

- **Type:** Standaard SPI MicroSD-kaartmodule
- **Functies:**
  - 3.3V/5V compatibel
  - SPI-interface (compatibel met ESP32)
  - Level shifting ingebouwd
  - Kaartdetectiepin
- **Prijsklasse:** $1-3
- **Leverancier:** Amazon, AliExpress, SparkFun
- **Productlinks:**
  - SparkFun: MicroSD Transflash Breakout
  - Generiek: MicroSD Card Module SPI (AliExpress/Amazon)

### 6. MicroSD-kaart

**Aanbevolen:** SanDisk Ultra of Samsung EVO

- **Capaciteit:** 8GB minimum, 16-32GB aanbevolen
- **Type:** Class 10 of hoger
- **Formaat:** FAT32
- **Prijsklasse:** $5-15
- **Leverancier:** Amazon, Best Buy, elektronica winkels
- **Productlinks:**
  - SanDisk Ultra 16GB MicroSDHC
  - Samsung EVO Plus 32GB MicroSDHC

### 7. Stroombeheercomponenten (Optioneel maar Aanbevolen)

**Voor Auto-Uitschakeling/Batterijbescherming:**

- **Spanningsmonitor:** LM393 Comparator Module (of gebruik ESP32 ADC)
- **MOSFET:** IRF540N of vergelijkbare N-kanaal MOSFET (voor stroomschakeling)
- **Doel:** Monitor batterijspanning, auto-uitschakeling wanneer voertuig uit staat
- **Prijsklasse:** $2-5 totaal
- **Leverancier:** AliExpress, Amazon
- **Zoektermen:** "LM393 comparator module", "IRF540N MOSFET"

### 8. Passieve Componenten

**Weerstanden:**
- 10kΩ weerstanden (2-3 stuks) - Pull-up/pull-down, spanningsdeler (R1)
- 2.2kΩ weerstand (1 stuk) - Spanningsdeler (R2) voor 12V-monitoring
- 120Ω weerstand (1 stuk) - CAN-busafsluiting (indien nodig)
- 220Ω weerstanden (3 stuks) - LED-stroombeperking (indien LED's worden gebruikt)
- **Prijsklasse:** $1-2
- **Leverancier:** Amazon, AliExpress, elektronicaleveranciers

**Condensatoren:**
- 100µF 16V elektrolytisch (2 stuks) - Voedingsfiltering
- 10µF keramisch (2 stuks) - Ontkoppeling
- 0.1µF keramisch (4-5 stuks) - Ontkoppeling
- **Prijsklasse:** $2-3
- **Leverancier:** Amazon, AliExpress, elektronicaleveranciers

**Diodes:**
- 1N4007 of vergelijkbaar (1 stuk) - Omgekeerde polariteitsbescherming
- **Prijsklasse:** $0.50
- **Leverancier:** Amazon, AliExpress, elektronicaleveranciers

### 9. PCB/Prototypebord

**Optie A:** Perfboard/Protoboard
- **Type:** Perfboard of stripboard
- **Grootte:** ~50x70mm (past in behuizing)
- **Prijsklasse:** $2-5
- **Leverancier:** Amazon, AliExpress, elektronicaleveranciers

**Optie B:** Aangepaste PCB (Aanbevolen voor productie)
- **Ontwerp:** KiCad of Eagle
- **Productie:** JLCPCB, PCBWay, OSH Park
- **Prijsklasse:** $10-30 voor 5 borden
- **Leverancier:** JLCPCB.com, PCBWay.com, OSH Park

### 10. Behuizing

**Aanbevolen:** Aangepaste 3D-geprinte Behuizing

- **Materiaal:** PLA of PETG (hittebestendig)
- **Ontwerpvereisten:**
  - Past OBD2-connector
  - Accommodates alle componenten
  - USB-poorttoegang voor programmeren
  - Ventilatiegaten
  - Montagepunten
- **Alternatief:** Standaard projectdoos (wijzig indien nodig)
- **Prijsklasse:** $5-20 (3D-printen) of $10-30 (aangepaste doos)
- **Leverancier:** 3D-printservices, lokale makerspace, Amazon

### 11. Connectors en Bedrading

- **Jumperdraden:** Mannelijk-naar-mannelijk, mannelijk-naar-vrouwelijk (geassorteerd)
- **Headerpinnen:** 2.54mm pitch (voor modules)
- **Draad:** 22-24 AWG gevlochten draad
- **Krimpkous:** Diverse maten
- **Prijsklasse:** $5-10
- **Leverancier:** Amazon, AliExpress, elektronicaleveranciers

### 12. Zekering en Bescherming

- **Zekering:** 1A automobielzekering met houder
- **Doel:** Bescherm voertuig elektrisch systeem
- **Prijsklasse:** $2-5
- **Leverancier:** Amazon, automobielonderdelenwinkels
- **Zoektermen:** "automotive fuse 1A holder"

### 13. Status-LED's (Optioneel)

- **LED's:** 3mm of 5mm (Rood, Groen, Blauw)
- **Weerstanden:** 220Ω (3 stuks) voor LED-stroombeperking
- **Doel:** Stroom, Bluetooth, SD-kaartstatus
- **Prijsklasse:** $2-3
- **Leverancier:** Amazon, AliExpress, elektronicaleveranciers

## Totale Geschatte Kosten

- **Basisbouw (perfboard):** $30-50
- **Productiebouw (aangepaste PCB):** $40-70
- **Met 3D-geprinte behuizing:** +$10-20

## Pinverbindingssamenvatting

**ESP32 GPIO-toewijzingen (Geverifieerd - Geen Conflicten):**
- CAN TX: GPIO 5
- CAN RX: GPIO 4
- SD-kaart SPI:
  - MOSI: GPIO 23
  - MISO: GPIO 19
  - SCK: GPIO 18
  - CS: GPIO 2 (gewijzigd van GPIO 5 om conflict te vermijden)
- Bluetooth: Ingebouwd (geen GPIO nodig)
- USB: Ingebouwd (voor programmeren)
- Stroommonitor ADC: GPIO 34 (ADC1_CH6, alleen input)

**OBD2 Pinverbindingen:**
- Pin 16: 12V Voeding (naar spanningsregelaar input via zekering)
- Pin 4: Aarde
- Pin 5: Aarde
- Pin 6: CAN High (naar CAN-transceiver)
- Pin 14: CAN Low (naar CAN-transceiver)

## Stroombeheerstrategie

1. **Diepe Slaapmodus:** ESP32 gaat in diepe slaap wanneer voertuig uit staat
2. **Wake-triggers:**
   - CAN-busactiviteit (indien ondersteund)
   - Periodieke wake (elke 10-30 minuten om status te controleren)
   - Bluetooth-verbindingsverzoek
3. **Batterijbescherming:** Monitor 12V-lijn via ADC, uitschakeling als spanning onder 11V daalt (duidt op motor uit)

## Programmeeropties

1. **USB-programmeren:** Via ingebouwde CP2102/CP2104 USB-naar-Serial
2. **OTA-updates:** Implementeer Over-The-Air updates via Wi-Fi (na initiële USB-setup)

## Aanvullende Opmerkingen

- **Geen batterij nodig** - OBD2-voeding is voldoende
- **Stroombeheer is cruciaal** - implementeer diepe slaap om batterijleegloop te voorkomen
- **CAN-afsluiting:** Mogelijk 120Ω-weerstand nodig over CAN High/Low (controleer voertuigvereisten)
- **Testen:** Test op werkbank met 12V-voeding voordat u in voertuig installeert
- **Pin-conflict Opgelost:** SD-kaart CS verplaatst van GPIO 5 naar GPIO 2 om conflict met CAN TX te vermijden

## Aanbevolen Montagevolgorde

1. Test ESP32-bord met USB-verbinding
2. Test spanningsregelaar met 12V-input (werkbanktest)
3. Test CAN-transceivercommunicatie
4. Test SD-kaartmodule
5. Monteer op perfboard/protoboard
6. Test compleet systeem op werkbank
7. Ontwerp en print behuizing
8. Finale montage en voertuigtesten

