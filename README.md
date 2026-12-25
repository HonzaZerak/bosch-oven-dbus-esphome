# Bosch Serie 8 oven → Home Assistant (BSH D-Bus 2 sniffer, ESPHome)

Bring a **Bosch built-in oven without Home Connect** (tested: **HBG6750S1**, Serie 8, 2017) into
Home Assistant by **listening** to the internal bus between the control panel and the power board.
An ESP8266 (NodeMCU) reads the bus – **it never sends anything to the oven**.

> ☕ **Like it? Support the project:** [ko-fi.com/honza26255](https://ko-fi.com/honza26255) ☕ – thank you!

![Bosch Serie 8 oven](docs/oven-front.jpg)
*Control panel of my oven (Bosch Serie 8, no Home Connect) baking with 4D hot air at 160 °C – the same values appear in Home Assistant (see the entities below).*

## What you get in Home Assistant

| Entity | Description |
|---|---|
| Temperature | actual cavity temperature (°C) |
| Function | all 13 heating functions by name (4D hot air, top/bottom heat, grill, pizza, …) |
| Set temperature / Grill level | target °C, or grill level 1–3 |
| Heating | heating active |
| Door | open / closed |
| Preheated | set temperature reached |
| Finished | cooking timer ran out (oven sends an event) |
| Power / Energy | power draw in W (from the bus) + kWh |
| Panel state | off / display on / selecting / running |
| Clock / Clock mismatch | oven time + detection of a power failure (clock reset) |

Not available on the bus: **remaining cooking time** (the panel keeps the countdown internally).

## Hardware

* ESP8266 NodeMCU (or D1 mini), USB charger
* 4× 36 kΩ, 2× 10 kΩ resistors (or any divider giving ≈ 3 V from 5 V)
* ~2 m of cable (UTP works well)

### Oven connector (control panel ↔ power board, 4 wires)

**All 4 wires of the oven harness are orange** – identify them by **position**: with the connector as it sits
on the control-panel board (wires leaving to the side), count **from the bottom up: 1-2-3-4**.

![D-Bus connector X102 in place](docs/oven-panel-connector.jpg)
*Oven pulled out of the cabinet: the D-Bus connector X102 on the back of the control-panel module, with the original 4-wire orange cable plugged in.*

![Oven connector – 4 orange wires, pin 1 at the bottom](docs/connector-photo.jpg)
*Connector on the back of the control-panel module (next to the X102 label), oven pulled out. All four wires are orange; pin 1 is the bottom one.*

| Pin (bottom → top) | Function | Example UTP extension colour |
|---|---|---|
| 1 (bottom) | **24 V** bus supply – **never connect to the ESP** | orange |
| 2 | **DATA**, 5 V idle, 19200 8N1 | white/orange |
| 3 | **GND** (bonded to the chassis) | blue |
| 4 (top) | 5 V idle, no traffic seen | white/blue |

Measure before connecting: pin 1 ≈ 24 V, pins 2 and 4 ≈ 5 V against pin 3 (GND / chassis).
The UTP colours are just what I used for the extension cable – use any, but mark them.

![wiring](docs/wiring.png)

Put the 36 kΩ series resistor **at the oven end** of the cable, the 10k+36k to GND at the ESP.

![Entities in Home Assistant](docs/ha-entities.png)
*What you get in Home Assistant – real entities and values from my installation.*

## Protocol (BSH D-Bus 2)

* 19200 baud, 8N1, idle high, single shared data line
* Frame: `[L] [dest] [cmd hi] [cmd lo] [data …] [CRC16-XMODEM hi lo]` + ACK byte `(dest & 0xF0) | 0x0A`
  (`L` = number of bytes starting at `cmd`)

| dest | cmd | data | meaning |
|---|---|---|---|
| 0x21 | 72 06 | `01 TT TT` | cavity temperature °C |
| 0x21 | 72 17 | `01 XX` | door: `01` closed, `00` open |
| 0x21 | 72 39 | `00 PP PP …` | power draw (W) |
| 0x21 | 72 1F | `SS SS SS 07 DE 01 02` | clock: seconds since midnight (date never set) |
| 0x11 | 72 01 | `01 FN TT TT` | function `FN` + set temperature (grill: level 1–3) |
| 0x11 | 72 0D | `01 FF/00` | heating active / inactive |
| 0x11 | 72 04 | `01 01/00` | heating running / paused |
| 0x41 | 72 23 | `00 SS 00 00` | panel state: 00 off, 03 display, 0C setting time, 33/F0 selecting, C0 running |
| 0x41 | 72 0C | `04 00 3C` / `0A 00 01` / `09 00 01` | program finished / switched off / switched on |
| 0x01 | 70 00 | `01` / `00` | appliance on / off |

Function codes (`FN`): `00` off, `05` 4D hot air, `02` top/bottom heat, `2E` hot air eco,
`03` top/bottom eco, `06` hot air grilling, `08` full-surface grill, `07` centre-surface grill,
`0C` pizza, `18` slow cooking, `0B` bottom heat, `0A` defrost, `0E` keep warm, `0F` plate warming.

Set `log_vse: true` in the YAML to log every frame – useful for decoding other models.
Please open an issue with your model and captures!

## Installation

1. Copy `bosch-oven-dbus.yaml` into ESPHome, add `wifi_ssid` / `wifi_password` to your secrets.
2. Flash the ESP on the bench (USB), then wire it to the oven as shown above.
3. Add the device in Home Assistant (ESPHome integration).

## Code
The complete ESPHome firmware is in **[`bosch-oven-dbus.yaml`](bosch-oven-dbus.yaml)**.

1. In the ESPHome Device Builder (Home Assistant add-on) create a new device and replace its YAML with the content of `bosch-oven-dbus.yaml`
   (or copy the file into your `esphome/` folder).
2. Add these keys to your ESPHome `secrets.yaml`: `wifi_ssid`, `wifi_password`, `api_encryption_key`, `ota_password`, `ap_password`
   (only the ones the YAML uses – look for `!secret`).
3. Adjust the pins / sensor addresses marked in the comments, then **Install** (first time over USB, later over Wi-Fi).
4. Home Assistant discovers the device automatically (ESPHome integration).

## Home Assistant examples
Notify when the oven is preheated:
```yaml
automation:
  - alias: "Oven preheated"
    triggers:
      - trigger: state
        entity_id: binary_sensor.bosch_oven_preheated
        to: "on"
    actions:
      - action: notify.mobile_app_your_phone
        data:
          title: "Oven"
          message: "Preheated to {{ states('sensor.bosch_oven_set_temperature') }} °C"
```
Dashboard card:
```yaml
type: entities
title: Oven
entities:
  - sensor.bosch_oven_function
  - sensor.bosch_oven_temperature
  - sensor.bosch_oven_set_temperature
  - binary_sensor.bosch_oven_heating
  - binary_sensor.bosch_oven_preheated
  - binary_sensor.bosch_oven_door
  - sensor.bosch_oven_power
```

## Troubleshooting
* **"Bus OK" off / 0 frames per minute** – check the divider and that DATA is on pin 2 (pins counted from the bottom).
* **Function shows "Unknown (code XX)"** – your oven uses other codes; set `log_vse: true` in the YAML and share the log.
* **Never connect pin 1 (24 V) to the ESP.**

## ⚠️ Safety & disclaimer

* The oven is hard-wired to **230/400 V**. **Switch off the circuit breaker** before opening anything.
  The power board is not isolated from mains.
* Measure only with the cover closed and probes on the low-voltage connector.
* Opening the appliance voids the warranty. **You do this at your own risk.**
* Not affiliated with BSH / Bosch. "Bosch" is a trademark of its owner, used only to describe compatibility.

## More projects by OLAF

* [samsung-washer-ww90ta-esphome](https://github.com/Olaf-laboratory/samsung-washer-ww90ta-esphome) – Samsung WW90TA washer – panel line sniffer
* [aeg-dryer-macs-esphome](https://github.com/Olaf-laboratory/aeg-dryer-macs-esphome) – AEG/Electrolux condenser dryer – MACS bus
* [viessmann-vitodens-opentherm-esphome](https://github.com/Olaf-laboratory/viessmann-vitodens-opentherm-esphome) – Viessmann Vitodens 111-W boiler – OpenTherm control (DIYLESS shield)
* [gas-meter-pulse-counter-esphome](https://github.com/Olaf-laboratory/gas-meter-pulse-counter-esphome) – Gas meter pulse counter, reading stored in flash
* [grundfos-upm3-pwm-monitor-esphome](https://github.com/Olaf-laboratory/grundfos-upm3-pwm-monitor-esphome) – Grundfos UPM3 circulation pump monitor (PWM feedback)
* [tigo-taptap-usr-dr134-home-assistant](https://github.com/Olaf-laboratory/tigo-taptap-usr-dr134-home-assistant) – Tigo optimizers without cloud – USR-DR134 + TapTap
* [acer-projector-rs232-esphome](https://github.com/Olaf-laboratory/acer-projector-rs232-esphome) – Acer projector – RS232 control & lamp hours
* [wattrouter-eco-usb-reader](https://github.com/Olaf-laboratory/wattrouter-eco-usb-reader) – WATTrouter ECO – USB read-only reader
* [electricity-meter-dlms-esphome](https://github.com/Olaf-laboratory/electricity-meter-dlms-esphome) – Smart electricity meter EG.D (DLMS RS485, RJ-12)
* [tapo-c200-unbrick-uart-recovery](https://github.com/Olaf-laboratory/tapo-c200-unbrick-uart-recovery) – Tapo C200 v1 unbrick – UART console + hidden Ethernet recovery
* [solax-ev-charger-solar-home-assistant](https://github.com/Olaf-laboratory/solax-ev-charger-solar-home-assistant) – SolaX X3-HAC EV charger – smart solar & off-peak charging (blueprints)
* [home-assistant-voice-pe-custom-wake-word](https://github.com/Olaf-laboratory/home-assistant-voice-pe-custom-wake-word) – Voice PE – train your own wake word (Home Assistant add-on)

## Author

**OLAF** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).
