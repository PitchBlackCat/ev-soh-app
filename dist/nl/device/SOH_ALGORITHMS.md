# Batterij State of Health (SOH) Schatting Algoritmen

## Overzicht

Dit document beschrijft algoritmen voor het schatten van batterij State of Health (SOH) met behulp van beschikbare OBD2/CAN bus parameters, zonder volledige 24-uurs laad/ontlaadcycli te vereisen.

## Algoritme Ontwerpprincipes

### Belangrijkste Beperkingen
- **Geen Volledige Cycli:** Kan geen complete laad/ontlaadcycli uitvoeren
- **Gedeeltelijke Data:** Beperkt tot beschikbare OBD2/CAN bus parameters
- **Real-World Gebruik:** Moet werken met normale rij/laadpatronen
- **Nauwkeurigheid vs. Snelheid:** Balans tussen nauwkeurigheid en benodigde tijd

### Algoritme Vereisten
- **Meerdere Methoden:** Combineer verschillende schattingsmethoden voor nauwkeurigheid
- **Historische Data:** Verzamel data over tijd voor verbeterde nauwkeurigheid
- **Calibratie:** Mogelijk voertuig-specifieke calibratie nodig
- **Validatie:** Vergelijk met bekende batterijomstandigheden indien mogelijk

## Methode 1: Capaciteitsverval Analyse

### Principe
Volg werkelijke geleverde energie vergeleken met verwachte energie op basis van SOC veranderingen, vergelijkend met originele/nieuwe batterijcapaciteit.

### Algoritme

```
1. Verzamel data tijdens laad/ontlaadcycli:
   - SOC_start, SOC_end
   - Spanning (V) over tijd
   - Stroom (I) over tijd
   - Temperatuur (T) over tijd

2. Bereken overgedragen energie:
   Energy = ∫(V × I) dt
   
3. Bereken verwachte energie uit SOC verandering:
   Expected_Energy = (SOC_end - SOC_start) × Nominal_Capacity × Nominal_Voltage
   
4. Bereken werkelijke capaciteit:
   Actual_Capacity = Energy / (SOC_end - SOC_start)
   
5. Bereken SOH:
   SOH = (Actual_Capacity / Original_Capacity) × 100%
```

### Implementatie Details

**Dataverzameling:**
- Minimale cyclus: 20% SOC verandering
- Meerdere cycli voor gemiddelde
- Temperatuurcorrectie: Capaciteit neemt af bij lage temperaturen

**Temperatuurcorrectie:**
```
Corrected_Capacity = Measured_Capacity × Temperature_Factor(T)
Temperature_Factor(T) = 1.0 + α × (T - T_ref)
where α ≈ 0.01/°C, T_ref = 25°C
```

**Nauwkeurigheid:**
- **Enkele Cyclus:** ±5-10% nauwkeurigheid
- **Meerdere Cycli (10+):** ±2-5% nauwkeurigheid
- **Benodigde Tijd:** Dagen tot weken van dataverzameling

### Voordelen
- Directe capaciteitsmeting
- Werkt met gedeeltelijke cycli
- Relatief eenvoudige implementatie

### Nadelen
- Vereist meerdere cycli voor nauwkeurigheid
- Gevoelig voor meetfouten
- Temperatuurcorrecties nodig

## Methode 2: Interne Weerstand Schatting

### Principe
Bereken interne weerstand uit spanningsval tijdens stroomveranderingen. Hogere weerstand geeft degradatie aan.

### Algoritme

```
1. Identificeer belastingsveranderingsgebeurtenissen:
   - Versnelling (ontlaadstroom toename)
   - Regeneratie (laadstroom toename)
   - Plotselinge stroomveranderingen (ΔI > drempelwaarde)

2. Voor elke belastingsverandering:
   - Meet spanning voor: V1
   - Meet spanning na: V2
   - Meet stroom voor: I1
   - Meet stroom na: I2
   
3. Bereken weerstand:
   R = (V1 - V2) / (I2 - I1)
   
4. Gemiddelde weerstand over meerdere gebeurtenissen:
   R_avg = mean(R_values)
   
5. Bereken SOH uit weerstand:
   SOH = (R_new / R_current) × 100%
   or
   SOH = 100% - (R_current - R_new) / (R_end_of_life - R_new) × 100%
```

### Implementatie Details

**Dataverzameling:**
- Hoge frequentie bemonstering: 10-100 Hz
- Vang spanning/stroom tijdens belastingsveranderingen
- Filter ruis en transiënten

**Weerstandsberekening:**
- Gebruik meerdere belastingsveranderingsgebeurtenissen
- Gemiddelde of mediaan filtering
- Sluit uitschieters uit

**Baseline Weerstand:**
- Referentieweerstand nodig voor nieuwe batterij
- Of gebruik fabrikantspecificaties
- Typisch: 10-50 mΩ voor EV batterijpacks

**SOH Schatting:**
```
If R_new and R_eol (end of life) known:
  SOH = 100% × (R_eol - R_current) / (R_eol - R_new)

Typical resistance increase: 50-100% over battery life
```

### Voordelen
- Snelle schatting (minuten tot uren)
- Werkt met normaal rijden
- Sterke correlatie met degradatie

### Nadelen
- Vereist hoge frequentie bemonstering
- Gevoelig voor temperatuur
- Heeft baseline weerstandswaarde nodig

## Methode 3: Spanningscurve Analyse

### Principe
Analyseer spanningsgedrag tijdens laad/ontlaad. Gedegradeerde batterijen tonen verschillende spanningscurves vergeleken met nieuwe batterijen.

### Algoritme

```
1. Verzamel spanningsdata tijdens laad/ontlaad:
   - Spanning (V) vs SOC
   - Stroom (I) voor C-rate correctie
   - Temperatuur (T) voor correctie

2. Normaliseer spanningscurve:
   - Map spanning naar SOC (0-100%)
   - Corrigeer voor C-rate en temperatuur
   
3. Extraheer curve kenmerken:
   - Spanning op specifieke SOC punten (bijv. 20%, 50%, 80%)
   - Curve helling in verschillende regio's
   - Spanningsplateau kenmerken
   - Curve gladheid/onregelmatigheden
   
4. Vergelijk met referentiecurve:
   - Gebruik bekende goede batterijcurve als referentie
   - Bereken afwijking metrics
   - Identificeer degradatiepatronen
   
5. Schat SOH uit curve afwijking:
   SOH = f(curve_features, reference_features)
```

### Implementatie Details

**Kenmerk Extractie:**
- Spanning op belangrijke SOC punten: V@20%, V@50%, V@80%
- Gemiddelde spanning: V_avg = mean(V)
- Spanningsbereik: V_range = max(V) - min(V)
- Curve helling: dV/dSOC

**Degradatie Indicatoren:**
- Lagere spanning bijzelfde SOC
- Verminderd spanningsbereik
- Gewijzigde curvevorm
- Toegenomen curve onregelmatigheid

**Machine Learning Potentieel:**
- Train model op spanningscurves vs. SOH
- Gebruik neurale netwerken of regressie
- Vereist trainingsdata

### Voordelen
- Werkt met gedeeltelijke cycli
- Kan specifieke degradatiemodi identificeren
- Potentieel voor hoge nauwkeurigheid met ML

### Nadelen
- Vereist referentiecurves
- Complexe implementatie
- Mogelijk machine learning nodig

## Methode 4: Celbalans Analyse

### Principe
Monitor individuele celspanningen. Slechte celbalans geeft degradatie aan, vooral zwakke/falende cellen.

### Algoritme

```
1. Verzamel individuele celspanningen:
   - V_cell[i] voor elke cel i
   - Meerdere metingen over tijd
   
2. Bereken balans metrics:
   - Gemiddelde celspanning: V_mean = mean(V_cell)
   - Standaarddeviatie: σ = std(V_cell)
   - Maximale afwijking: ΔV_max = max(V_cell) - min(V_cell)
   - Celspanning bereik: V_range = max(V_cell) - min(V_cell)
   
3. Identificeer zwakke cellen:
   - Cellen met spanning significant onder gemiddelde
   - Cellen met hoge spanningsvariatie
   - Cellen die spanningslimieten naderen
   
4. Bereken balans-gebaseerde SOH:
   SOH_balance = 100% - (σ / V_mean) × K
   where K is calibration factor
   
5. Combineer met andere methoden:
   SOH = weighted_average(SOH_methods)
```

### Implementatie Details

**Balans Metrics:**
- Goede balans: σ < 10 mV
- Matige onbalans: 10-50 mV
- Slechte balans: > 50 mV (geeft problemen aan)

**Zwakke Cel Detectie:**
- Identificeer cellen consistent onder gemiddelde
- Volg celspanning trends over tijd
- Markeer cellen die falen naderen

**SOH Schatting:**
```
If σ_new and σ_eol known:
  SOH = 100% × (σ_eol - σ_current) / (σ_eol - σ_new)
```

### Voordelen
- Identificeert specifieke probleemcellen
- Vroege waarschuwing van celfalen
- Werkt met normale bedrijfsvoering

### Nadelen
- Vereist individuele celspanningdata
- Niet alle voertuigen bieden dit
- Geeft mogelijk niet direct totale SOH aan

## Methode 5: Laad/Ontlaadefficiëntie

### Principe
Volg energie in vs. energie uit. Gedegradeerde batterijen hebben lagere efficiëntie.

### Algoritme

```
1. Tijdens laadcyclus:
   - Meet energie in: E_in = ∫(V × I) dt (where I > 0)
   - Meet SOC verandering: ΔSOC_charge
   
2. Tijdens ontlaadcyclus:
   - Meet energie uit: E_out = ∫(V × I) dt (where I < 0)
   - Meet SOC verandering: ΔSOC_discharge
   
3. Bereken efficiëntie:
   Efficiency = E_out / E_in × 100%
   
4. Bereken SOH uit efficiëntie:
   SOH = (Efficiency_current / Efficiency_new) × 100%
   
   Typical new battery efficiency: 90-95%
   Degraded battery efficiency: 85-90%
```

### Implementatie Details

**Energieberekening:**
- Integreer vermogen over tijd
- Houd rekening met laadverliezen
- Temperatuurcorrecties

**Efficiëntie Tracking:**
- Volg over meerdere cycli
- Gemiddelde voor nauwkeurigheid
- Sluit extreme omstandigheden uit

**SOH Schatting:**
```
If Efficiency_new and Efficiency_eol known:
  SOH = 100% × (Efficiency_current - Efficiency_eol) / 
              (Efficiency_new - Efficiency_eol)
```

### Voordelen
- Directe efficiëntiemeting
- Werkt met gedeeltelijke cycli
- Relatief eenvoudig

### Nadelen
- Vereist complete laad/ontlaadcycli
- Gevoelig voor meetfouten
- Kan tijd kosten om data te verzamelen

## Methode 6: Gecombineerde Multi-Methode Aanpak

### Principe
Combineer meerdere schattingsmethoden voor verbeterde nauwkeurigheid en betrouwbaarheid.

### Algoritme

```
1. Bereken SOH met elke methode:
   - SOH_capacity = Methode 1 resultaat
   - SOH_resistance = Methode 2 resultaat
   - SOH_voltage = Methode 3 resultaat
   - SOH_balance = Methode 4 resultaat
   - SOH_efficiency = Methode 5 resultaat

2. Weeg elke methode op basis van:
   - Data beschikbaarheid
   - Methode betrouwbaarheid
   - Historische nauwkeurigheid
   
3. Bereken gewogen gemiddelde:
   SOH = Σ(w_i × SOH_i) / Σ(w_i)
   
   where w_i are weights for each method

4. Bereken betrouwbaarheidsinterval:
   Confidence = f(data_quality, method_agreement, historical_accuracy)
```

### Implementatie Details

**Gewichtstoewijzing:**
- Capaciteitsmethode: w = 0.3 (indien voldoende data)
- Weerstandsmethode: w = 0.3 (indien baseline beschikbaar)
- Spanningscurve: w = 0.2 (indien referentie beschikbaar)
- Celbalans: w = 0.1 (indien celdata beschikbaar)
- Efficiëntie: w = 0.1 (indien cyclusdata beschikbaar)

**Betrouwbaarheidsberekening:**
- Hoge betrouwbaarheid: Methoden komen overeen, goede data kwaliteit
- Gemiddelde betrouwbaarheid: Enige overeenkomst, matige data
- Lage betrouwbaarheid: Methoden komen niet overeen, slechte data

**Adaptieve Gewichten:**
- Pas gewichten aan op basis van data beschikbaarheid
- Verhoog gewicht voor methoden met betere data
- Verlaag gewicht voor onbetrouwbare methoden

### Voordelen
- Verbeterde nauwkeurigheid
- Betrouwbaardere schattingen
- Werkt met beperkte data

### Nadelen
- Complexere implementatie
- Vereist calibratie
- Mogelijk historische data nodig

## Implementatiestrategie

### Fase 1: Basis Implementatie
1. Implementeer Methode 1 (Capaciteitsverval)
2. Verzamel data over meerdere cycli
3. Basis SOH schatting

### Fase 2: Verbeterde Implementatie
1. Voeg Methode 2 toe (Interne Weerstand)
2. Voeg Methode 4 toe (Celbalans) indien data beschikbaar
3. Combineer methoden met eenvoudige gemiddelde

### Fase 3: Geavanceerde Implementatie
1. Voeg Methode 3 toe (Spanningscurve)
2. Voeg Methode 5 toe (Efficiëntie)
3. Implementeer gewogen combinatie
4. Voeg betrouwbaarheidsintervallen toe

## Calibratievereisten

### Voertuig-Specifieke Calibratie
- Originele batterijcapaciteit
- Baseline interne weerstand
- Referentie spanningscurves
- Typische efficiëntiewaarden

### Databronnen
- Fabrikantspecificaties
- Initiële metingen (indien nieuwe batterij)
- Community data (indien beschikbaar)
- Historische tracking

## Validatie en Testen

### Testgevallen
1. Bekende goede batterij (nieuw of recent getest)
2. Bekende gedegradeerde batterij (indien beschikbaar)
3. Meerdere voertuigen vanzelfde model
4. Langetermijn tracking (maanden/jaren)

### Nauwkeurigheidsdoelen
- **Initiële Schatting:** ±10% nauwkeurigheid
- **Na Calibratie:** ±5% nauwkeurigheid
- **Met Historische Data:** ±2-3% nauwkeurigheid

## Volgende Stappen

1. **Implementeer Basis Methoden:** Start met capaciteitsverval en weerstand
2. **Verzamel Testdata:** Test met werkelijke voertuigen
3. **Valideer Nauwkeurigheid:** Vergelijk met bekende batterijomstandigheden
4. **Verfijn Algoritmen:** Verbeter op basis van validatieresultaten
5. **Voeg Geavanceerde Methoden Toe:** Implementeer spanningscurve en efficiëntiemethoden
6. **Combineer Methoden:** Implementeer gewogen combinatie aanpak

