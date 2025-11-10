# EV Batterij State of Health Testapparaat

## Projectomvang

**Doel:** Maak een apparaat dat in de OBD2-poort van een EV wordt aangesloten om de batterij State of Health (SOH) te schatten zonder volledige 24-uurs laad/ontlaadcycli te vereisen.

## Haalbaarheidsbeoordeling

### Belangrijkste Uitdaging
Traditionele batterij SOH-testing vereist een volledige laad/ontlaadcyclus (24+ uur), wat onpraktisch is. We moeten SOH schatten met behulp van beschikbare OBD2/CAN-busgegevens.

### Onderzoeksbevindingen

**Standaard OBD2-beperkingen:**
- Standaard OBD2 PIDs richten zich op motor/emissiediagnostiek (niet van toepassing op EV's)
- Beperkte batterijgegevens beschikbaar via standaard PIDs
- De meeste EV-batterijgegevens zijn fabrikant-specifiek (niet gestandaardiseerd)
- EV-tractiebatterijen (hoogspanning) verschillen van 12V-accessoirebatterijen

**EV-batterijgegevensbeschikbaarheid:**
- **Fabrikant-specifieke PIDs:** De meeste EV-fabrikanten gebruiken propriëtaire CAN-busberichten voor batterijgegevens
- **Batterijbeheersysteem (BMS):** EV's hebben BMS dat batterijgezondheid monitort, maar toegang varieert per fabrikant
- **Gegevenstoegang:** Kan fabrikant-specifieke diagnostische protocollen vereisen buiten standaard OBD2
- **Voertuigcompatibiliteit:** Varieert aanzienlijk per merk/model

**Potentiële Parameters voor SOH-schatting:**
1. **State of Charge (SOC)** - Beschikbaar op de meeste EV's via fabrikant-specifieke PIDs
2. **Batterijspanning** - Packspanning en individuele celspanningen (indien toegankelijk)
3. **Batterijstroom** - Laad/ontlaadstroom
4. **Batterijtemperatuur** - Pack- en celtemperaturen
5. **Capaciteitsgeschiedenis** - Historische capaciteitsgegevens (indien gelogd door BMS)
6. **Interne weerstand** - Kan worden berekend uit spanning/stroom tijdens belastingswijzigingen
7. **Laad/ontlaadrendement** - Energie in vs. energie uit
8. **Spanningscurveanalyse** - Spanningsgedrag tijdens gedeeltelijke cycli
9. **Celspanningsbalans** - Variatie tussen individuele celspanningen
10. **Laad/ontlaadsnelheid** - C-snelheid tijdens bedrijf

**Haalbaarheidsconclusie:**
- **Gedeeltelijk haalbaar** - Hangt sterk af van voertuigfabrikant en model
- **Tesla:** Beperkte OBD2-toegang, kan propriëtaire protocollen of directe CAN-bustoegang vereisen
- **Nissan Leaf:** Sommige batterijgegevens toegankelijk via OBD2/CAN-bus (bekend om toegankelijke batterijgegevens)
- **Chevy Bolt:** Batterijgegevens beschikbaar via fabrikant-specifieke PIDs
- **Andere EV's:** Varieert aanzienlijk per fabrikant

**Aanbevolen Benadering:**
1. Begin met voertuigen die bekende OBD2-batterijgegevenstoegang hebben (Nissan Leaf, Chevy Bolt, sommige Hyundai/Kia-modellen)
2. Gebruik fabrikant-specifieke CAN-busberichten (niet alleen standaard OBD2)
3. Implementeer meerdere schattingsmethoden:
   - Capaciteitsvervalschatting uit historische gegevens
   - Interne weerstandsberekening uit spanning/stroom tijdens belastingswijzigingen
   - Spanningscurveanalyse tijdens gedeeltelijke cycli
   - Temperatuurgebaseerde degradatiemodellen
   - Celbalansanalyse
4. Combineer meerdere indicatoren voor nauwkeurigere SOH-schatting
5. Verzamel gegevens in de loop van de tijd om nauwkeurigheid te verbeteren

## SOH-schattingsmethoden

### Methode 1: Capaciteitsvervalanalyse
- Volg werkelijke geleverde energie vs. verwachte energie op basis van SOC-wijzigingen
- Vergelijk met originele/nieuwe batterijcapaciteit
- Vereist historische gegevensverzameling over meerdere laadcycli

### Methode 2: Interne weerstandsschatting
- Bereken weerstand uit spanningsdaling tijdens stroomwijzigingen
- Hogere weerstand duidt op degradatie
- Formule: R = ΔV / ΔI tijdens belastingswijzigingen

### Methode 3: Spanningscurveanalyse
- Analyseer spanningsgedrag tijdens laden/ontladen
- Gedegradeerde batterijen tonen verschillende spanningscurves
- Vergelijk met bekende goede batterijcurves

### Methode 4: Temperatuurgebaseerde degradatie
- Monitor batterijtemperatuur tijdens bedrijf
- Gedegradeerde batterijen kunnen abnormale temperatuurpatronen tonen
- Combineer met andere indicatoren

### Methode 5: Celbalansanalyse
- Monitor individuele celspanningen (indien toegankelijk)
- Slechte celbalans duidt op degradatie
- Bereken standaarddeviatie van celspanningen

### Methode 6: Laad/ontlaadrendement
- Volg energie in vs. energie uit
- Gedegradeerde batterijen hebben lager rendement
- Vereist nauwkeurige stroom- en spanningsmetingen

## Implementatiestrategie

### Fase 1: Onderzoek en Gegevensverzameling
- Onderzoek specifieke CAN-busberichten voor doel-EV-modellen
- Identificeer toegankelijke batterijparameters per voertuig
- Documenteer fabrikant-specifieke protocollen

### Fase 2: Hardware-ontwikkeling
- ESP32-gebaseerd apparaat (zelfde hardware als origineel plan)
- CAN-businterface voor fabrikant-specifieke berichten
- Gegevenslogboek naar SD-kaart
- Bluetooth voor mobiele app-communicatie

### Fase 3: Firmware-ontwikkeling
- CAN-busberichtparsing voor EV-batterijgegevens
- Gegevensverzameling en -opslag
- SOH-berekeningsalgoritmen
- Implementatie van meerdere schattingsmethoden

### Fase 4: Algoritme-ontwikkeling
- Implementeer meerdere SOH-schattingsmethoden
- Combineer methoden voor verbeterde nauwkeurigheid
- Machine learning potentieel voor patroonherkenning
- Kalibratie voor verschillende EV-modellen

### Fase 5: Testen en Validatie
- Test met bekende goede batterijen
- Test met gedegradeerde batterijen (indien beschikbaar)
- Vergelijk resultaten met volledige cyclus tests
- Verfijn algoritmen op basis van resultaten

## Technische Overwegingen

### CAN-bustoegang
- Mogelijk toegang tot meerdere CAN-bussen nodig (niet alleen OBD2)
- Sommige EV's hebben aparte CAN-bussen voor batterij/BMS
- Kan directe CAN-busverbinding vereisen (niet alleen OBD2-poort)

### Gegevensverzamelingsvereisten
- Gegevens moeten in de loop van de tijd worden verzameld (dagen/weken) voor nauwkeurigheid
- Real-time gegevensverzameling tijdens rijden/laden
- Historische gegevensopslag en -analyse

### Nauwkeurigheidsbeperkingen
- Zonder volledige cyclus zal nauwkeurigheid lager zijn dan traditionele methoden
- Meerdere gecombineerde methoden kunnen nauwkeurigheid verbeteren
- Kalibratie per voertuigmodel kan nodig zijn

### Voertuigcompatibiliteit
- Begin met goed gedocumenteerde voertuigen (Nissan Leaf, Chevy Bolt)
- Breid uit naar andere modellen naarmate protocollen worden reverse-engineered
- Kan verschillende firmware/configuraties per voertuig vereisen

## Volgende Stappen

1. **Onderzoek specifieke EV-modellen** - Identificeer welke voertuigen toegankelijke batterijgegevens hebben
2. **Reverse engineer CAN-protocollen** - Documenteer fabrikant-specifieke berichten
3. **Prototype gegevensverzameling** - Test met echte EV om te zien welke gegevens beschikbaar zijn
4. **Ontwikkel SOH-algoritmen** - Implementeer schattingsmethoden
5. **Valideer nauwkeurigheid** - Vergelijk met bekende batterijcondities

## Taken

- [ ] Onderzoek welke EV-modellen toegankelijke batterijgegevens hebben via OBD2/CAN-bus (Nissan Leaf, Chevy Bolt, Tesla, etc.)
- [ ] Onderzoek fabrikant-specifieke CAN-busprotocollen voor batterijgegevenstoegang
- [ ] Identificeer welke batterijparameters toegankelijk en nuttig zijn voor SOH-schatting
- [ ] Ontwerp SOH-schattingsalgoritmen met behulp van beschikbare parameters (capaciteitsverval, interne weerstand, spanningscurves, etc.)
- [ ] Werk apparaatspecificaties en BOM bij indien nodig voor EV-batterijtesting (mogelijk extra CAN-bustoegang nodig)

