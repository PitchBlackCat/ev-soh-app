# ESP32 Pin-toewijzingen - Geverifieerde Configuratie

## Pin-toewijzingssamenvatting

Dit document verifieert de GPIO pin-toewijzingen voor het OBD2 ESP32-apparaat om te zorgen dat er geen conflicten of beperkingen zijn.

## Toegewezen Pinnen

### CAN-buscommunicatie
- **CAN TX:** GPIO 5
- **CAN RX:** GPIO 4

**Verificatie:**
- GPIO 4: Algemeen doel I/O, geen beperkingen
- GPIO 5: Algemeen doel I/O, strapping pin (bootmodus), maar veilig voor output na boot
- Beide pinnen ondersteunen digitaal I/O en kunnen worden gebruikt voor CAN-communicatie

### SD-kaart (SPI-interface)
- **MOSI:** GPIO 23
- **MISO:** GPIO 19
- **SCK:** GPIO 18
- **CS:** GPIO 2

**Verificatie:**
- GPIO 18: Algemeen doel I/O, geen beperkingen, standaard SPI SCK
- GPIO 19: Algemeen doel I/O, geen beperkingen, standaard SPI MISO
- GPIO 23: Algemeen doel I/O, geen beperkingen, standaard SPI MOSI
- GPIO 2: Strapping pin (bootmodus), maar veilig voor output na boot; gewijzigd van GPIO 5 om conflict te vermijden

**Opmerking:** GPIO 2 is een strapping pin die de bootmodus beïnvloedt. Zorg ervoor dat deze HIGH wordt getrokken tijdens boot (de meeste SD-kaartmodules hebben pull-up op CS-lijn).

### Stroommonitoring
- **Spanningsmonitor ADC:** GPIO 34

**Verificatie:**
- GPIO 34: Alleen input-pin, perfect voor ADC-spanningsmonitoring
- Onderdeel van ADC1 (12-bit ADC)
- Kan niet als output worden gebruikt, wat prima is voor spanningsdetectie

### Ingebouwde Functies (Geen GPIO Vereist)
- **Bluetooth:** Ingebouwd, geen GPIO-pinnen nodig
- **Wi-Fi:** Ingebouwd, geen GPIO-pinnen nodig
- **USB:** Ingebouwd, gebruikt toegewijde pinnen (niet GPIO)

## Pin-conflictoplossing

### Oorspronkelijk Conflict
- **Probleem:** GPIO 5 was toegewezen aan zowel CAN TX als SD CS
- **Oplossing:** SD CS gewijzigd naar GPIO 2
- **Verificatie:** Er bestaan geen andere conflicten

## Pin-beperkingen en Overwegingen

### Strapping Pinnen (Gebruik met Voorzichtigheid)
- **GPIO 0:** Moet HIGH zijn tijdens boot (flashmodus)
- **GPIO 2:** Moet HIGH zijn tijdens boot (bootmodusselectie)
- **GPIO 5:** Moet HIGH zijn tijdens boot (SD-kaartmodus)
- **GPIO 12:** Moet LOW zijn tijdens boot (flashspanning)
- **GPIO 15:** Moet HIGH zijn tijdens boot (bootmodus)

**Ons Gebruik:**
- GPIO 2 (SD CS): Veilig om als output te gebruiken na boot, SD-kaartmodules hebben meestal pull-up
- GPIO 5 (CAN TX): Veilig om als output te gebruiken na boot

### Alleen Input-pinnen (GPIO 34, 35, 36, 39)
- Kunnen niet als outputs worden gebruikt
- Goed voor ADC, spanningsmonitoring, sensoren
- GPIO 34 gebruikt voor spanningsmonitoring - perfecte pasvorm

### SPI-pinnen (Standaard)
- GPIO 23 (MOSI), GPIO 19 (MISO), GPIO 18 (SCK) zijn standaard SPI-pinnen
- Kunnen indien nodig worden hermapt, maar deze zijn optimaal
- Geen conflicten met andere randapparatuur

## Alternatieve Pin-toewijzingen (Indien Nodig)

Als GPIO-conflicten optreden, hier zijn alternatieven:

### CAN-busalternatieven
- CAN TX: GPIO 17, GPIO 16, GPIO 22
- CAN RX: GPIO 16, GPIO 17, GPIO 22

### SD-kaart CS-alternatieven
- GPIO 15 (strapping pin, moet HIGH zijn tijdens boot)
- GPIO 13
- GPIO 12 (strapping pin, moet LOW zijn tijdens boot - niet aanbevolen)

### Spanningsmonitor-alternatieven
- GPIO 35 (alleen input, ADC1_CH7)
- GPIO 36 (alleen input, ADC1_CH0)
- GPIO 39 (alleen input, ADC1_CH3)

## Hardwareverbindingssamenvatting

### ESP32 naar CAN-transceiver
```
ESP32 GPIO 5 (CAN TX) → MCP2551 TXD
ESP32 GPIO 4 (CAN RX) → MCP2551 RXD
ESP32 GND → MCP2551 GND
ESP32 3.3V → MCP2551 VCC (als 3.3V module) of gebruik level shifter
```

### ESP32 naar SD-kaartmodule
```
ESP32 GPIO 23 (MOSI) → SD Module MOSI
ESP32 GPIO 19 (MISO) → SD Module MISO
ESP32 GPIO 18 (SCK) → SD Module SCK
ESP32 GPIO 2 (CS) → SD Module CS
ESP32 3.3V → SD Module VCC
ESP32 GND → SD Module GND
```

### ESP32 naar Spanningsmonitor
```
OBD2 Pin 16 (12V) → Spanningsdeler → ESP32 GPIO 34 (ADC)
ESP32 GND → Spanningsdeler GND
```

**Spanningsdelerberekening:**
- Gebruik 10kΩ en 2.2kΩ weerstanden voor ~2.2V max (12V → 2.2V)
- ESP32 ADC max input: 3.3V
- Formule: Vout = Vin × (R2 / (R1 + R2))
- Voor 12V input: 12V × (2.2k / (10k + 2.2k)) = 2.16V (veilig)

## Verificatiechecklist

- [x] Geen GPIO pin-conflicten
- [x] Strapping pinnen veilig gebruikt (GPIO 2, GPIO 5)
- [x] Alleen input-pinnen correct gebruikt (GPIO 34)
- [x] SPI-pinnen zijn standaard en compatibel
- [x] CAN-pinnen zijn algemeen doel I/O
- [x] Alle pinnen zijn toegankelijk op ESP32-DevKitC
- [x] Voeding en massaverbindingen gedefinieerd
- [x] Spanningsmonitorcircuit ontworpen

## Testaanbevelingen

1. **Boottest:** Verifieer dat apparaat correct opstart met alle verbindingen
2. **CAN-test:** Verzend/ontvang CAN-berichten om communicatie te verifiëren
3. **SD-test:** Lees/schrijf bestanden om SD-kaartfunctionaliteit te verifiëren
4. **ADC-test:** Meet spanningsdeleroutput komt overeen met verwachte waarden
5. **Stroomtest:** Verifieer dat alle componenten correct opstarten
6. **Conflicttest:** Gebruik alle functies gelijktijdig om te verifiëren dat er geen interferentie is

## Opmerkingen

- Alle pin-toewijzingen zijn geverifieerd voor ESP32-DevKitC-32E/32UE
- Verschillende ESP32-borden kunnen verschillende pin-indelingen hebben
- Verifieer altijd pinnummers op uw specifieke bord
- Overweeg het gebruik van pin-definities in code voor eenvoudige wijzigingen
- Documenteer pinwijzigingen in firmwarecommentaren

