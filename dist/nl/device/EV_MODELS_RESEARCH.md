# EV Modellen Batterij Data Toegankelijkheid Onderzoek

## Overzicht

Dit document vat onderzoek samen naar welke elektrische voertuigmodellen toegankelijke batterijdata hebben via OBD2/CAN bus voor State of Health (SOH) schatting.

## Belangrijkste Bevindingen

### Algemene Observaties

- **Standaardisatie Uitdaging:** In tegenstelling tot ICE voertuigen zijn EV batterijdiagnostieken niet gestandaardiseerd tussen fabrikanten
- **Eigendomsrechten Protocollen:** De meeste fabrikanten gebruiken propriëtaire CAN bus berichten en PIDs voor batterijdata
- **Derde Partij Tools:** Verschillende apps hebben protocollen reverse-engineered (Leaf Spy, Scan My Tesla)
- **Data Beschikbaarheid:** Verschilt aanzienlijk per fabrikant en modeljaar

## Voertuig-Specifieke Analyse

### Nissan Leaf

**Batterij Data Toegankelijkheid:** ✅ **GOED**

- **Bekende Tools:** Leaf Spy app heeft succesvol toegang tot gedetailleerde batterijdata
- **Beschikbare Data:**
  - State of Charge (SOC)
  - State of Health (SOH) - 12-bar gauge data
  - Batterijcapaciteit (Ah)
  - Individuele celspanningen
  - Batterijtemperatuur
  - Laad/ontlaadstroom
  - Historische capaciteitsdata
- **Toegangsmethode:** OBD2 poort met ELM327 adapter
- **Protocol:** Fabrikant-specifieke PIDs via CAN bus
- **Battery Energy Control Module (BECM):** Toegankelijk via scan tool
- **Notities:** Een van de meest toegankelijke EV's voor batterijdiagnostiek

**Aanbeveling:** ✅ **Uitstekend startpunt** - Goed gedocumenteerd en toegankelijk

### Chevy Bolt EV

**Batterij Data Toegankelijkheid:** ✅ **GOED**

- **Beschikbare Data:**
  - State of Charge (SOC)
  - Batterijspanning en stroom
  - Batterijtemperatuur
  - Fabrikant-specifieke PIDs beschikbaar
- **Toegangsmethode:** OBD2 poort met verbeterde diagnostische tools
- **Protocol:** GM-specifieke diagnostische protocollen
- **Notities:** Batterijdata toegankelijk via fabrikant-specifieke PIDs

**Aanbeveling:** ✅ **Goede kandidaat** - Toegankelijke batterijdata

### Tesla Modellen (Model 3, Model Y, Model S, Model X)

**Batterij Data Toegankelijkheid:** ⚠️ **BEPERKT**

- **Bekende Tools:** Scan My Tesla app (vereist extra hardware)
- **Uitdagingen:**
  - Beperkte OBD2 toegang (Tesla gebruikt propriëtair diagnostisch systeem)
  - Mogelijk directe CAN bus toegang vereist (niet alleen OBD2 poort)
  - Propriëtaire protocollen niet publiekelijk gedocumenteerd
- **Beschikbare Data (indien toegankelijk):**
  - State of Charge (SOC)
  - Batterijspanning en stroom
  - Batterijtemperatuur
  - Enkele BMS data
- **Toegangsmethode:** 
  - OBD2 poort (beperkt)
  - Directe CAN bus toegang (meer uitgebreid)
  - Tesla's diagnostische poort (propriëtair)
- **Notities:** Meest uitdagend om toegang te krijgen, vereist gespecialiseerde hardware/software

**Aanbeveling:** ⚠️ **Geavanceerd project** - Niet aanbevolen voor initiële ontwikkeling

### Hyundai/Kia EV's (Kona EV, Niro EV, Ioniq EV)

**Batterij Data Toegankelijkheid:** ✅ **MATIG**

- **Beschikbare Data:**
  - State of Charge (SOC)
  - Batterijspanning en stroom
  - Batterijtemperatuur
  - Sommige modellen tonen SOH via fabrieks scan tools
- **Toegangsmethode:** OBD2 poort met fabrikant-specifieke protocollen
- **Protocol:** Hyundai/Kia propriëtaire diagnostische protocollen
- **Notities:** Enkele batterijdata toegankelijk, verschilt per modeljaar

**Aanbeveling:** ✅ **Matige kandidaat** - De moeite waard om te onderzoeken

### BMW i3

**Batterij Data Toegankelijkheid:** ⚠️ **MATIG**

- **Beschikbare Data:**
  - State of Charge (SOC)
  - Batterijspanning en stroom
  - Batterijtemperatuur
- **Toegangsmethode:** OBD2 poort, mogelijk BMW-specifieke tools vereist
- **Notities:** Beperkte publieke documentatie over batterijdata toegang

**Aanbeveling:** ⚠️ **Matige kandidaat** - Beperkte documentatie

### Ford Mustang Mach-E, F-150 Lightning

**Batterij Data Toegankelijkheid:** ❓ **ONBEKEND**

- **Beperkte Informatie:** Nieuwere modellen, beperkte publieke documentatie
- **Toegangsmethode:** OBD2 poort (standaard)
- **Notities:** Mogelijk toegankelijke data, maar vereist onderzoek

**Aanbeveling:** ❓ **Onderzoek nodig** - Niet aanbevolen voor initiële ontwikkeling

### Volkswagen ID. Serie, Audi e-tron

**Batterij Data Toegankelijkheid:** ⚠️ **MATIG**

- **Beschikbare Data:**
  - State of Charge (SOC)
  - Batterijspanning en stroom
  - Batterijtemperatuur
- **Toegangsmethode:** OBD2 poort met VW/Audi diagnostische protocollen
- **Notities:** Enkele data toegankelijk, mogelijk VCDS of vergelijkbare tools vereist

**Aanbeveling:** ⚠️ **Matige kandidaat** - Vereist gespecialiseerde kennis

## Samenvatting Tabel

| Voertuig Model | Data Toegankelijkheid | Aanbevolen voor Ontwikkeling | Notities |
|--------------|-------------------|---------------------------|-------|
| Nissan Leaf | ✅ Uitstekend | ✅ **JA** | Best gedocumenteerd, Leaf Spy app beschikbaar |
| Chevy Bolt | ✅ Goed | ✅ **JA** | Toegankelijk via fabrikant PIDs |
| Hyundai/Kia EV's | ✅ Matig | ✅ **Misschien** | Enkele data toegankelijk |
| Tesla Modellen | ⚠️ Beperkt | ❌ **NEE** | Vereist gespecialiseerde hardware |
| BMW i3 | ⚠️ Matig | ⚠️ **Misschien** | Beperkte documentatie |
| VW/Audi EV's | ⚠️ Matig | ⚠️ **Misschien** | Vereist gespecialiseerde tools |
| Ford EV's | ❓ Onbekend | ❌ **NEE** | Te nieuw, beperkte info |

## Aanbevolen Ontwikkelingsstrategie

### Fase 1: Start met Beste Kandidaten
1. **Nissan Leaf** - Primaire doel (beste documentatie)
2. **Chevy Bolt** - Secundaire doel (goede toegankelijkheid)

### Fase 2: Uitbreiden naar Andere Modellen
- Na succesvolle implementatie op Leaf/Bolt
- Onderzoek en reverse-engineer protocollen voor andere modellen
- Bouw model-specifieke firmware/configuraties

### Fase 3: Geavanceerde Modellen
- Tesla (vereist aanzienlijk extra werk)
- Andere fabrikanten naarmate protocollen worden ontdekt

## Data Toegangsmethoden

### Methode 1: Standaard OBD2 PIDs
- **Beperking:** Zeer beperkt voor EV batterijdata
- **Gebruik:** Basis voertuiginfo, enkele generieke parameters

### Methode 2: Fabrikant-Specifieke PIDs
- **Vereiste:** Reverse-engineered of gedocumenteerde PIDs
- **Voorbeelden:** Leaf Spy PIDs, GM-specifieke PIDs
- **Gebruik:** Toegang tot gedetailleerde batterijdata

### Methode 3: Directe CAN Bus Toegang
- **Vereiste:** Toegang tot voertuig's CAN bus (niet alleen OBD2)
- **Gebruik:** Meest uitgebreide data toegang
- **Uitdaging:** Mogelijk extra hardwareverbindingen vereist

### Methode 4: Propriëtaire Diagnostische Tools
- **Voorbeelden:** VCDS (VW/Audi), Tech2 (GM), etc.
- **Gebruik:** Fabrikant-goedgekeurde toegang
- **Beperking:** Duur, mogelijk niet geschikt voor consumentenapparaat

## Derde Partij Tools Referentie

### Leaf Spy (Nissan Leaf)
- **Platform:** iOS, Android
- **Functie:** Uitgebreide batterijdiagnostiek
- **Data Toegang:** OBD2 via ELM327 adapter
- **Waarde:** Uitstekende referentie voor toegankelijke PIDs

### Scan My Tesla
- **Platform:** Android
- **Functie:** Tesla batterijdiagnostiek
- **Data Toegang:** Vereist extra CAN bus adapter
- **Waarde:** Referentie voor Tesla data toegangsmethoden

## Juridische en Ethische Overwegingen

- **Reverse Engineering:** Mogelijk noodzakelijk maar controleer juridische implicaties
- **Garantie:** Zorg dat apparaat voertuiggarantie niet ongeldig maakt
- **Veiligheid:** Moet niet interfereren met voertuigveiligheidssystemen
- **Data Privacy:** Overweeg dataverzameling en opslagpraktijken

## Volgende Stappen

1. **Verkrijg Testvoertuigen:** Zorg voor toegang tot Nissan Leaf en/of Chevy Bolt
2. **Onderzoek Specifieke PIDs:** Documenteer exacte CAN bus berichten voor doelvoertuigen
3. **Prototype Dataverzameling:** Test welke data daadwerkelijk toegankelijk is
4. **Documenteer Protocollen:** Maak gedetailleerde protocoldocumentatie
5. **Bouw Model Database:** Breid uit naar andere voertuigen naarmate protocollen worden ontdekt

