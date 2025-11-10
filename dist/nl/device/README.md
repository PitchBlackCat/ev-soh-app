# EV Batterij SOH Testapparaat

Deze map bevat alle documentatie en firmware voor het ESP32-gebaseerde draagbare diagnostische apparaat dat in de OBD2-poort van een EV wordt aangesloten om de batterij State of Health (SOH) te schatten.

## Overzicht

Het apparaat is een draagbaar ESP32-gebaseerd diagnostisch gereedschap dat:
- In de OBD2-poort van een EV wordt aangesloten op aanvraag (niet permanent geïnstalleerd)
- Batterijgegevens via OBD2/CAN-bus benadert (fabrikant-specifieke protocollen)
- Batterijparameters verzamelt (SOC, spanning, stroom, temperatuur, celspanningen)
- Batterij State of Health (SOH) schat met behulp van meerdere algoritmen
- Meetgegevens opslaat op microSD-kaart voor administratie
- Communiceert met de telefoonapp via Bluetooth
- Ontworpen voor monteurs en autoverkopers om snel batterijgezondheidsmetingen uit te voeren
- Geïnformeerde beslissingen mogelijk maakt: monteurs kunnen batterijwissels aanbevelen, verkopers kunnen batterijwaarde beoordelen

## Documentatie

Snelle navigatie naar alle apparaatdocumentatie:

- **[BOM.md](BOM.md)** - Materialenlijst  
  Volledige boodschappenlijst met onderdeelnummers, specificaties, leveranciers en prijzen. Alle componenten die nodig zijn om het apparaat te bouwen.

- **[PIN_ASSIGNMENTS.md](PIN_ASSIGNMENTS.md)** - GPIO Pin-configuratie  
  Gedetailleerde pin-toewijzingen voor ESP32 GPIO-pinnen, geverifieerd voor geen conflicten. Bevat:
  - CAN-buspinnen (GPIO 4, 5)
  - SD-kaart SPI-pinnen (GPIO 2, 18, 19, 23)
  - Spanningsmonitoring (GPIO 34)
  - Hardwareverbindingsdiagrammen

- **[IMPLEMENTATION_SUMMARY.md](IMPLEMENTATION_SUMMARY.md)** - Implementatiesamenvatting  
  Overzicht van de apparaatimplementatie, inclusief hardware- en firmwaredetails.

- **[EV_MODELS_RESEARCH.md](EV_MODELS_RESEARCH.md)** - EV-modellen Onderzoek  
  Onderzoek naar welke EV-modellen toegankelijke batterijgegevens hebben:
  - Voertuig-specifieke gegevenstoegankelijkheid
  - Aanbevolen doelvoertuigen (Nissan Leaf, Chevy Bolt)
  - Referentie van derden tools (Leaf Spy, Scan My Tesla)

- **[CAN_PROTOCOLS_RESEARCH.md](CAN_PROTOCOLS_RESEARCH.md)** - CAN-busprotocollen  
  Fabrikant-specifieke CAN-busprotocollen voor batterijgegevens:
  - Nissan Leaf-protocoldetails
  - Chevy Bolt-protocoldetails
  - Tesla-protocoluitdagingen
  - Implementatiestrategieën

- **[SOH_PARAMETERS.md](SOH_PARAMETERS.md)** - SOH-schattingsparameters  
  Batterijparameters toegankelijk via OBD2/CAN-bus:
  - Parameterbeschrijvingen en beschikbaarheid
  - Bruikbaarheid voor SOH-schatting
  - Gegevensverzamelingsvereisten
  - Parameterprioriteit en combinaties

- **[SOH_ALGORITHMS.md](SOH_ALGORITHMS.md)** - SOH-schattingsalgoritmen  
  Algoritmen voor het schatten van batterij SOH:
  - Capaciteitsvervalanalyse
  - Interne weerstandsschatting
  - Spanningscurveanalyse
  - Celbalansanalyse
  - Laad/ontlaadrendement
  - Gecombineerde multi-methodebenadering

- **[.mdc/context.mdc](../.mdc/context.mdc)** - Onderzoekscontext  
  Uitgebreide technische onderzoeksbevindingen inclusief:
  - OBD2-voedingsspecificaties
  - ESP32-hardwaredetails
  - CAN-buscommunicatieprotocollen
  - Stroombeheerstrategieën
  - Componentcompatibiliteitsnotities

## Hardwarevereisten

- ESP32-DevKitC-32E of 32UE ontwikkelingsbord
- OBD2 16-pins mannelijke connector
- MCP2551 of SN65HVD230 CAN-transceiver
- LM2596S spanningsregelaar (12V naar 3.3V)
- MicroSD-kaartmodule (SPI-interface)
- Diverse passieve componenten (weerstanden, condensatoren, diodes)
- Zie [BOM.md](BOM.md) voor volledige lijst

## Voeding

- **Gevoed door OBD2-poort** - Pin 16 levert 12V (500mA-1A typisch)
- **Geen externe batterij nodig** - OBD2-voeding is voldoende
- **Draagbaar ontwerp** - Sluit aan wanneer nodig, koppel los wanneer klaar
- **Geen stroombeheer nodig** - Apparaat wordt alleen gebruikt tijdens actieve metingen

## Geschatte Kosten

- Basisbouw (perfboard): $30-50
- Productiebouw (aangepaste PCB): $40-70
- Met 3D-geprinte behuizing: +$10-20

## Volgende Stappen

1. **Bestel Componenten** - Gebruik [BOM.md](BOM.md) als boodschappenlijst
2. **Ontwerp PCB** (optioneel) - Gebruik KiCad of Eagle, of begin met perfboard
3. **3D-print Behuizing** - Ontwerp behuizing om OBD2-connector te passen
4. **Monteer Hardware** - Volg pin-toewijzingen in [PIN_ASSIGNMENTS.md](PIN_ASSIGNMENTS.md)
5. **Bekijk Implementatie** - Controleer [IMPLEMENTATION_SUMMARY.md](IMPLEMENTATION_SUMMARY.md) voor details
6. **Onderzoek Protocollen** - Bekijk [CAN_PROTOCOLS_RESEARCH.md](CAN_PROTOCOLS_RESEARCH.md) en [EV_MODELS_RESEARCH.md](EV_MODELS_RESEARCH.md)
7. **Begrijp Algoritmen** - Bestudeer [SOH_ALGORITHMS.md](SOH_ALGORITHMS.md) en [SOH_PARAMETERS.md](SOH_PARAMETERS.md)
8. **Ontwikkel Firmware** - Arduino IDE met ESP32 board-pakket
9. **Test** - Test eerst op de werkbank, daarna voertuigtests

## Firmware-ontwikkeling

Firmware wordt ontwikkeld met Arduino IDE met het ESP32 board-pakket. Belangrijkste functies om te implementeren:

- OBD2-protocolcommunicatie (ISO 15765-4 CAN)
- Fabrikant-specifieke CAN-busberichtparsing (Nissan Leaf, Chevy Bolt, etc.)
- Batterijparameterverzameling (SOC, spanning, stroom, temperatuur, celspanningen)
- SOH-schattingsalgoritmen (meerdere methoden)
- SD-kaart gegevenslogboek (meetrecords)
- Bluetooth-communicatieprotocol
- Snelle meetmodus - verzamel en analyseer batterijgegevens efficiënt
- Real-time gegevensverzameling en -analyse voor diagnostiek op aanvraag

## Belangrijke Opmerkingen

- **Draagbaar Gebruik:** Apparaat is ontworpen voor metingen op aanvraag, niet voor permanente installatie
- **Veiligheid:** Voeg zekering (1A) en omgekeerde polariteitsbescherming toe. Apparaat moet READ-ONLY zijn - stuur nooit commando's die voertuiggedrag wijzigen
- **Testen:** Test altijd op de werkbank met 12V-voeding voordat u het in voertuigen gebruikt
- **CAN-afsluiting:** Mogelijk 120Ω-weerstand nodig over CAN High/Low (controleer voertuigvereisten)
- **Voertuigcompatibiliteit:** Begin met Nissan Leaf of Chevy Bolt (beste gedocumenteerd). Andere voertuigen vereisen mogelijk aanvullend onderzoek
- **Verbeterde OBD2-adapter:** Mogelijk verbeterde OBD2-adapter nodig (niet alleen basis ELM327) voor sommige voertuigen om fabrikant-specifieke protocollen te benaderen
- **Directe CAN-toegang:** Sommige voertuigen (zoals Tesla) vereisen mogelijk directe CAN-bustoegang, niet alleen OBD2-poort
- **Gebruikssituatie:** Ontworpen voor monteurs en autoverkopers om snel batterijgezondheid te beoordelen en geïnformeerde beslissingen te nemen

## Bronnen

- ESP32 Documentatie: https://docs.espressif.com/projects/esp-idf/
- Arduino ESP32: https://github.com/espressif/arduino-esp32
- OBD2 Protocol: ISO 15765-4 (CAN-gebaseerd)
- CAN Bus: MCP2551 of SN65HVD230 transceiver

