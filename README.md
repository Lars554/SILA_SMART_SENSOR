# SILA Smart Sensor

Sensoren per lokaal die CO2, temperatuur, luchtvochtigheid en aanwezigheid meten en die waarden tonen in Home Assistant.

## Hoe het werkt

In elk lokaal hangt een **slave** (ESP32-S3) met een CO2-sensor (SCD30) en een aanwezigheidssensor (mmWave). Alle slaves hangen aan één kabel, de **RS-485-bus**.

Een **master** (Waveshare ESP32-P4-ETH) vraagt de slaves om beurt hun metingen op en stuurt ze via ethernet en MQTT naar **Home Assistant**. Daar verschijnt elk lokaal automatisch als apparaat, bv. *Lokaal P320*.

```
[slave P320]   [slave P321]   [slave ...]
     |              |              |
=========== RS-485-bus ============
     |
 [master] --ethernet--> Home Assistant
```

## Bestanden

| Bestand | Wat |
|---|---|
| `master.yaml` | Code voor de master |
| `slave.yaml` | Code voor een slave |

Beide draaien op ESPHome.

## Aan de slag

1. Zorg dat in Home Assistant de **Mosquitto broker**-add-on draait.
2. Vul in `slave.yaml` het lokaalnummer in bij `slave_id` (bv. `"P320"`) en flash de slave.
3. Vul in `master.yaml` alle lokalen in bij `slaves` (bv. `"P320,P321"`) en het IP-adres van Home Assistant bij `broker`. Flash de master.
4. Verbind de master met een netwerkkabel met hetzelfde netwerk als Home Assistant.
5. Verbind A, B, GND en 24V van alle nodes met elkaar.

De lokalen verschijnen nu vanzelf in Home Assistant onder **Instellingen > Apparaten en diensten > MQTT**.

## Een lokaal toevoegen

1. Flash een nieuwe slave met een nieuw `slave_id`.
2. Zet dat nummer erbij in `slaves` van de master en flash de master opnieuw.
3. Hang de slave aan de bus.

Het lokaalnummer moet in de slave en de master exact hetzelfde geschreven zijn.

## Werkt het niet?

- **Een lokaal geeft "geen antwoord":** controleer de bedrading (A, B, GND, 24V) en het lokaalnummer.
- **Geen data in Home Assistant:** klopt het IP-adres bij `broker` nog, zitten master en Home Assistant op hetzelfde netwerk, en draait Mosquitto?
- **Ethernet van de master werkt niet door externe voeding:** de spanning is te laag, minstens 5,0 V nodig op de 5 V-pin dus bekijk de connecties. 
