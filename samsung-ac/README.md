# Samsung WindFree Comfort S2 cez ESPHome

Home Assistant ovláda klímu `AR60F12C1AWNEU` cez **Samsung AC Local**. M5Stack ATOM Lite (C008) s modulom ATOMIC RS485 Base (A131) komunikuje s oboma jednotkami priamo po zbernici Samsung NASA. SmartThings na ovládanie ani meranie netreba.

## Zapojenie a konfigurácia

- [Zapojenie podľa dokumentácie Samsung HVAC Bus](https://docs.samsung-hvac.aran.net.tr/wiki/Hardware-Installation/): F1 → A, F2 → B. Pred prácou odpojiť napájanie a overiť označenie svoriek na konkrétnej jednotke.
- [Konfigurácia](samsung-ac.yaml) pre ESPHome 2026.9.1: RX `GPIO22`, TX `GPIO19`, 9 600 Bd, párna parita. Log `Discovered devices` potvrdil adresy `20.00.00` (vnútorná) a `10.00.00` (vonkajšia). Pri inom zapojení skontrolovať adresy v logu a upraviť `substitutions`.
- Na zostavenie treba v tomto priečinku vytvoriť `secrets.yaml` s položkami `api_encryption_key` (32 náhodných bajtov v Base64) a `ota_password`. Git tento súbor ignoruje. Po prvom nahratí firmvéru sa Wi-Fi nastavuje cez USB pomocou Improv Serial. Home Assistant používa šifrované ESPHome API.

## Ktoré údaje používa Home Assistant

| Karta alebo funkcia | Entita |
| --- | --- |
| Ovládanie a upozornenie na zapnutú klímu | `climate.living_room_samsung_ac_local_air_conditioner` |
| Living Room – teplota (°C) | `sensor.living_room_samsung_ac_local_room_temperature` |
| Living Room Humidity – vlhkosť (%) | `sensor.living_room_samsung_ac_local_room_humidity` |
| Balcony – teplota pri vonkajšej jednotke (°C) | `sensor.living_room_samsung_ac_local_outdoor_temperature` |
| Air Conditioner – príkon (W) | `sensor.living_room_samsung_ac_local_outdoor_unit_power_draw` |
| Energy – celková spotreba klímy (kWh) | `sensor.living_room_samsung_ac_local_outdoor_unit_energy_consumption` |

Aj vonkajšie senzory majú v názve `living_room`, lebo celý M5Stack je v HA priradený k obývačke. Karta **Balcony Humidity** stále používa samostatný senzor Xiaomi. Karta **Power** zobrazuje celkový príkon bytu zo Shelly.

Príkon posiela vonkajšia jednotka približne raz za minútu. Aj zapnutá klíma môže hlásiť 0 W. Preto sa upozornenie **Air Conditioner** zobrazuje podľa režimu `climate` (`heat`, `cool`, `dry`, `fan_only`, `auto`). Údaj **Heating or Cooling** môže po vypnutí zostať na `Heat`.
