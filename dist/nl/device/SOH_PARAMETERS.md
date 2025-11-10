# Batterij State of Health (SOH) Schatting Parameters

## Overzicht

Dit document identificeert welke batterijparameters toegankelijk zijn via OBD2/CAN bus en hun bruikbaarheid voor het schatten van batterij State of Health (SOH) zonder volledige laad/ontlaadcycli te vereisen.

## SOH Definitie

**State of Health (SOH)** wordt typisch gedefinieerd als:
- **Capaciteit-Gebaseerde SOH:** Huidige capaciteit / Originele capaciteit × 100%
- **Energie-Gebaseerde SOH:** Huidige energiecapaciteit / Originele energiecapaciteit × 100%
- **Algemeen Bereik:** 100% (nieuw) tot 0% (einde levensduur, typisch 70-80% voor vervanging)

## Toegankelijke Parameters via OBD2/CAN Bus

### 1. State of Charge (SOC)

**Beschikbaarheid:** ✅ **Hoog** - Beschikbaar op de meeste EV's

**Beschrijving:**
- Percentage van huidige laadniveau (0-100%)
- Berekend door BMS op basis van spanning, stroom en temperatuur

**Bruikbaarheid voor SOH:**
- **Direct:** Beperkt - SOC alleen geeft geen gezondheid aan
- **Indirect:** ✅ **Hoog** - Essentieel voor capaciteitsberekeningen
- **Methode:** Volg SOC veranderingen met energie input/output

**Dataverzameling:**
- Real-time monitoring tijdens laad/ontlaad
- Historische tracking over meerdere cycli
- Frequentie: 1-10 Hz aanbevolen

**SOH Schatting Gebruik:**
- Bereken werkelijke capaciteit uit SOC veranderingen
- Vergelijk met verwachte capaciteit
- Volg capaciteitsverval over tijd

### 2. Batterijspanning (Pack Spanning)

**Beschikbaarheid:** ✅ **Hoog** - Beschikbaar op de meeste EV's

**Beschrijving:**
- Totale batterijpack spanning
- Typisch 300-400V voor de meeste EV's
- Gemeten door BMS

**Bruikbaarheid voor SOH:**
- **Direct:** ⚠️ **Matig** - Spanning alleen beperkt
- **Indirect:** ✅ **Hoog** - Essentieel voor meerdere methoden
- **Methoden:**
  - Spanningscurve analyse
  - Interne weerstand berekening
  - Spanningsval tijdens belastingsveranderingen

**Dataverzameling:**
- Real-time monitoring
- Tijdens laad/ontlaadcycli
- Tijdens belastingsveranderingen (versnelling, regeneratie)
- Frequentie: 10-100 Hz voor nauwkeurige analyse

**SOH Schatting Gebruik:**
- Spanningscurve vorm analyse
- Spanningsval analyse (interne weerstand)
- Open circuit spanning (OCV) vs SOC relatie

### 3. Batterijstroom (Laad/Ontlaadstroom)

**Beschikbaarheid:** ✅ **Hoog** - Beschikbaar op de meeste EV's

**Beschrijving:**
- Stroom die in (laden, positief) of uit (ontladen, negatief) batterij stroomt
- Gemeten door BMS stroomsensoren
- Typisch in Ampère (A)

**Bruikbaarheid voor SOH:**
- **Direct:** ⚠️ **Laag** - Stroom alleen geeft geen gezondheid aan
- **Indirect:** ✅ **Kritisch** - Essentieel voor meerdere methoden
- **Methoden:**
  - Interne weerstand berekening
  - Capaciteitsberekening (stroomintegratie)
  - Laad/ontlaadefficiëntie

**Dataverzameling:**
- Real-time monitoring
- Tijdens alle bedrijfsomstandigheden
- Frequentie: 10-100 Hz voor nauwkeurige integratie

**SOH Schatting Gebruik:**
- Bereken interne weerstand: R = ΔV / ΔI
- Integreer stroom voor capaciteit: Q = ∫I dt
- Bereken energie: E = ∫V × I dt

### 4. Batterijtemperatuur

**Beschikbaarheid:** ✅ **Hoog** - Beschikbaar op de meeste EV's

**Beschrijving:**
- Batterijpack temperatuur
- Kan individuele cel/module temperaturen omvatten
- Gemeten door BMS temperatuursensoren
- Typisch in Celsius

**Bruikbaarheid voor SOH:**
- **Direct:** ⚠️ **Laag** - Temperatuur alleen geeft geen gezondheid aan
- **Indirect:** ✅ **Matig** - Belangrijk voor correcties
- **Methoden:**
  - Temperatuur-gebaseerde degradatiemodellen
  - Prestatiecorrectiefactoren
  - Thermisch gedrag analyse

**Dataverzameling:**
- Real-time monitoring
- Tijdens laad/ontlaad
- Frequentie: 1-10 Hz voldoende

**SOH Schatting Gebruik:**
- Corrigeer capaciteit/spanning voor temperatuur
- Identificeer abnormaal thermisch gedrag
- Volg temperatuur-gerelateerde degradatie

### 5. Individuele Celspanningen

**Beschikbaarheid:** ⚠️ **Variabel** - Hangt af van voertuig

**Beschrijving:**
- Spanning van individuele batterijcellen
- Gemeten door BMS celmonitoring circuits
- Typisch 3.0-4.2V per cel (Li-ion)

**Bruikbaarheid voor SOH:**
- **Direct:** ✅ **Hoog** - Celbalans geeft gezondheid aan
- **Indirect:** ✅ **Hoog** - Essentieel voor gedetailleerde analyse
- **Methoden:**
  - Celbalans analyse
  - Zwakke cel identificatie
  - Spanningsverdeling analyse

**Dataverzameling:**
- Real-time monitoring
- Tijdens laad/ontlaad
- Frequentie: 1-10 Hz voldoende

**SOH Schatting Gebruik:**
- Bereken celspanning standaarddeviatie
- Identificeer zwakke/falende cellen
- Monitor celbalans degradatie

### 6. Batterijcapaciteit (Nominaal/Werkelijk)

**Beschikbaarheid:** ⚠️ **Variabel** - Mogelijk berekend of gerapporteerd

**Beschrijving:**
- Totale batterijcapaciteit in Ah (Ampère-uren) of kWh (kilowattuur)
- Mogelijk gerapporteerd door BMS of berekend uit data
- Originele capaciteit vs. huidige capaciteit

**Bruikbaarheid voor SOH:**
- **Direct:** ✅ **Kritisch** - Directe SOH indicator
- **Berekening:** Uit SOC, stroom en tijddata
- **Methode:** Capaciteitsverval analyse

**Dataverzameling:**
- Mogelijk direct gerapporteerd door BMS
- Of berekend uit laad/ontlaadcycli
- Historische tracking over tijd

**SOH Schatting Gebruik:**
- Directe SOH berekening: SOH = Huidige Capaciteit / Originele Capaciteit
- Volg capaciteitsverval over tijd
- Vergelijk met fabrikantspecificaties

### 7. Laad/Ontlaadcycli

**Beschikbaarheid:** ⚠️ **Variabel** - Mogelijk gerapporteerd of geschat

**Beschrijving:**
- Aantal complete laad/ontlaadcycli
- Mogelijk gerapporteerd door BMS
- Of geschat uit gebruiks patronen

**Bruikbaarheid voor SOH:**
- **Direct:** ⚠️ **Matig** - Cyclustelling correleert met degradatie
- **Indirect:** ✅ **Matig** - Bruikbaar voor degradatiemodellen
- **Methode:** Cyclus-gebaseerde degradatiemodellen

**Dataverzameling:**
- Mogelijk gerapporteerd door BMS
- Of berekend uit laad/ontlaadgebeurtenissen
- Historische tracking

**SOH Schatting Gebruik:**
- Schat degradatie op basis van cyclustelling
- Combineer met andere parameters voor nauwkeurigheid
- Typische degradatie: 0.1-0.2% per cyclus

### 8. Interne Weerstand

**Beschikbaarheid:** ❌ **Niet Direct Beschikbaar** - Moet worden berekend

**Beschrijving:**
- Elektrische weerstand van batterijpack
- Neemt toe met degradatie
- Indirect gemeten uit spanning/stroom

**Bruikbaarheid voor SOH:**
- **Direct:** ✅ **Hoog** - Sterke indicator van gezondheid
- **Berekening:** R = ΔV / ΔI tijdens belastingsveranderingen
- **Methode:** Interne weerstand schatting

**Dataverzameling:**
- Bereken uit spanning en stroomdata
- Tijdens belastingsveranderingen (versnelling, regeneratie)
- Vereist hoge frequentie bemonstering

**SOH Schatting Gebruik:**
- Hogere weerstand geeft degradatie aan
- Volg weerstandstoename over tijd
- Vergelijk met baseline/nieuwe batterijweerstand

### 9. Laad/Ontlaadefficiëntie

**Beschikbaarheid:** ❌ **Niet Direct Beschikbaar** - Moet worden berekend

**Beschrijving:**
- Verhouding van energie uit tot energie in
- Gedegradeerde batterijen hebben lagere efficiëntie
- Typisch 90-95% voor nieuwe batterijen

**Bruikbaarheid voor SOH:**
- **Direct:** ✅ **Matig** - Efficiëntie neemt af met degradatie
- **Berekening:** Efficiëntie = Energie Uit / Energie In
- **Methode:** Efficiëntie-gebaseerde degradatie

**Dataverzameling:**
- Bereken uit spanning, stroom en tijd
- Tijdens complete laad/ontlaadcycli
- Vereist nauwkeurige energiemetingen

**SOH Schatting Gebruik:**
- Volg efficiëntieafname over tijd
- Lagere efficiëntie geeft degradatie aan
- Combineer met andere methoden

### 10. Spanningscurve Kenmerken

**Beschikbaarheid:** ✅ **Hoog** - Afgeleid uit spanningsdata

**Beschrijving:**
- Vorm van spanningscurve tijdens laad/ontlaad
- Gedegradeerde batterijen tonen verschillende curvevormen
- Analyse van spanningsgedrag

**Bruikbaarheid voor SOH:**
- **Direct:** ✅ **Matig** - Curvevorm geeft gezondheid aan
- **Analyse:** Vergelijk met bekende goede batterijcurves
- **Methode:** Spanningscurve analyse

**Dataverzameling:**
- Monitor spanning tijdens laad/ontlaad
- Hoge frequentie bemonstering (10-100 Hz)
- Meerdere cycli voor patroonherkenning

**SOH Schatting Gebruik:**
- Vergelijk curvevorm met referentie
- Identificeer degradatiepatronen
- Machine learning potentieel

## Parameter Prioriteit voor SOH Schatting

### Kritieke Parameters (Moet Hebben)
1. **State of Charge (SOC)** - Essentieel voor capaciteitsberekeningen
2. **Batterijspanning** - Vereist voor meerdere methoden
3. **Batterijstroom** - Vereist voor capaciteit en weerstandsberekeningen

### Belangrijke Parameters (Zeer Bruikbaar)
4. **Batterijtemperatuur** - Belangrijk voor correcties
5. **Individuele Celspanningen** - Uitstekend voor gedetailleerde analyse
6. **Batterijcapaciteit** - Directe SOH indicator indien beschikbaar

### Bruikbare Parameters (Verbeter Nauwkeurigheid)
7. **Laad/Ontlaadcycli** - Bruikbaar voor degradatiemodellen
8. **Interne Weerstand** - Sterke gezondheidsindicator (berekend)
9. **Laad/Ontlaadefficiëntie** - Aanvullende gezondheidsindicator (berekend)
10. **Spanningscurve Kenmerken** - Patroonanalyse (afgeleid)

## Dataverzamelingsvereisten

### Minimale Dataset
- SOC, Spanning, Stroom, Temperatuur
- Real-time verzameling tijdens bedrijf
- Historische data over meerdere cycli

### Optimale Dataset
- Alle bovenstaande parameters
- Individuele celspanningen
- Hoge frequentie bemonstering (10-100 Hz)
- Langetermijn historische data (weken/maanden)

### Dataverzamelingsfrequentie

| Parameter | Minimale Frequentie | Optimale Frequentie | Notities |
|-----------|------------------|-------------------|-------|
| SOC | 1 Hz | 10 Hz | Verandert langzaam |
| Spanning | 10 Hz | 100 Hz | Voor weerstandsberekening |
| Stroom | 10 Hz | 100 Hz | Voor integratienauwkeurigheid |
| Temperatuur | 1 Hz | 10 Hz | Verandert langzaam |
| Celspanningen | 1 Hz | 10 Hz | Indien beschikbaar |

## Parameter Combinaties voor SOH Methoden

### Methode 1: Capaciteitsverval Analyse
**Vereiste Parameters:**
- SOC (start en einde)
- Stroom (geïntegreerd over tijd)
- Spanning (voor energieberekening)
- Temperatuur (voor correctie)

### Methode 2: Interne Weerstand Schatting
**Vereiste Parameters:**
- Spanning (tijdens belastingsveranderingen)
- Stroom (tijdens belastingsveranderingen)
- Hoge frequentie bemonstering (10-100 Hz)

### Methode 3: Spanningscurve Analyse
**Vereiste Parameters:**
- Spanning (tijdens laad/ontlaad)
- SOC (voor curve mapping)
- Stroom (voor C-rate)
- Meerdere cycli voor patroonherkenning

### Methode 4: Celbalans Analyse
**Vereiste Parameters:**
- Individuele celspanningen
- Statistische analyse (gemiddelde, std dev)
- Historische tracking

### Methode 5: Efficiëntie Analyse
**Vereiste Parameters:**
- Spanning, Stroom, Tijd (voor energieberekening)
- Complete laad/ontlaadcycli
- Historische vergelijking

## Implementatie Aanbevelingen

### Fase 1: Basis Implementatie
- Verzamel: SOC, Spanning, Stroom, Temperatuur
- Implementeer: Capaciteitsverval analyse
- Doel: Basis SOH schatting

### Fase 2: Verbeterde Implementatie
- Voeg toe: Individuele celspanningen (indien beschikbaar)
- Implementeer: Celbalans analyse
- Voeg toe: Interne weerstand berekening
- Doel: Verbeterde nauwkeurigheid

### Fase 3: Geavanceerde Implementatie
- Voeg toe: Spanningscurve analyse
- Voeg toe: Efficiëntie analyse
- Implementeer: Multi-methode combinatie
- Doel: Hoge nauwkeurigheid SOH schatting

## Volgende Stappen

1. **Verifieer Parameter Beschikbaarheid:** Test met doelvoertuigen om toegankelijke parameters te bevestigen
2. **Implementeer Dataverzameling:** Bouw firmware om vereiste parameters te verzamelen
3. **Ontwikkel Algoritmen:** Implementeer SOH schattingsmethoden met beschikbare parameters
4. **Valideer Nauwkeurigheid:** Vergelijk resultaten met bekende batterijomstandigheden
5. **Verfijn Methoden:** Verbeter algoritmen op basis van validatieresultaten

