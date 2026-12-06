# ESPHome NeoPixel Menorah
 
A Home Assistant–controlled Chanukah menorah. It lights itself at the right time on each night of Chanukah, adding one candle per night, and it respects Shabbat timing.
 
![Completed NeoPixel Menorah](https://cdn-learn.adafruit.com/assets/assets/000/106/822/medium800/led_pixels_hero-2.jpg?1637685648)
 
*Photo: [Adafruit NeoPixel Menorah guide](https://learn.adafruit.com/neopixel-menorah) by Ruiz Brothers and Liz Clark.*
 
The hardware is Adafruit's NeoPixel Menorah. The original CircuitPython firmware is replaced with ESPHome running on an ESP32-C3, which exposes each candle to Home Assistant. A Home Assistant automation uses the **Jewish Calendar** integration to work out which night of Chanukah it is and when to light.
 
---
 
## Repository contents
 
| File | What it is |
|---|---|
| `menorah.yaml` | ESPHome firmware for the ESP32-C3 |
| `HomeAssistantAutomation.yaml` | Home Assistant automation that lights the menorah each night of Chanukah |
 
---
 
## Hardware
 
### Build instructions and 3D files
 
Follow Adafruit's guide for the full build: the 3D-printed parts, wiring and assembly.
 
**https://learn.adafruit.com/neopixel-menorah**
 
Changes from the Adafruit build:
 
- **Microcontroller:** an **ESP32-C3** board takes the place of the QT Py RP2040. This build used one similar to [this ESP32-C3 board on Amazon](https://www.amazon.com/dp/B0D47G24W3).
- **No on/off push button.** Skip the button and its wiring. All control happens in Home Assistant.
 
### Wiring
 
The nine NeoPixel mini buttons are wired as one chain, the same as in the Adafruit guide:
 
| NeoPixel chain | ESP32-C3 |
|---|---|
| DIN (data in) | **GPIO0** (the pad labeled `0`) |
| 5V | **5V** |
| GND | **GND** |
 
The board is powered over USB-C.
 
> If you wire the data line to a different pad, change `pin:` under `esp32_rmt_led_strip` in `menorah.yaml` to match. The pad label on your board must match the GPIO number in the YAML. For example, on a QT Py ESP32-C3 the pad marked "A0" is GPIO4, not GPIO0.
 
### LED order
 
The LEDs are numbered from the start of the data chain:
 
| LED index | Home Assistant entity |
|---|---|
| 0 | Candle 1 (far right) |
| 1 | Candle 2 |
| 2 | Candle 3 |
| 3 | Candle 4 |
| 4 | **Shamash** (center) |
| 5 | Candle 5 |
| 6 | Candle 6 |
| 7 | Candle 7 |
| 8 | Candle 8 (far left) |
 
---
 
## ESPHome firmware (`menorah.yaml`)
 
### Install
 
1. Add `menorah.yaml` to your ESPHome dashboard.
2. Set your own `wifi_ssid` and `wifi_password` in `secrets.yaml`. Generate a new API encryption key.
3. Flash the board over USB the first time. Later updates can go over the air.
4. Adopt the device in Home Assistant (**Settings → Devices & Services → ESPHome**).
 
### Entities exposed to Home Assistant
 
| Entity | Type | What it does |
|---|---|---|
| Candle 1 – Candle 8, Shamash | Light | Each candle can be switched on and off on its own. |
| **All Candles** | Switch | All on / all off. Shows "on" when any candle is lit. |
| **All Candles Color** | Light | Sets the color and brightness of every candle at once. Its own on/off state does nothing. |
| **Candle Flicker** | Switch | Turns a gentle candle-flicker effect on or off for every candle. |
| Menorah Restart | Switch | Reboots the ESP32. |
| IP Address / SSID / BSSID | Sensor | Wi-Fi diagnostics. |
 
### Global style
 
Color, brightness and flicker are set once and apply to the whole menorah:
 
- Changing **All Candles Color** updates every lit candle right away.
- Turning **Candle Flicker** on or off updates every lit candle right away.
- Any candle turned on later, by the automation, the **All Candles** switch or by hand, picks up the current color, brightness and flicker setting.
 
You can still give a single candle its own color. It keeps that color until the next change to **All Candles Color** or **Candle Flicker**.
 
The physical LED strip is marked `internal` and hidden from Home Assistant, so only the per-candle lights control it.
 
---
 
## Home Assistant automation (`HomeAssistantAutomation.yaml`)
 
### Requirements
 
- **[Jewish Calendar](https://www.home-assistant.io/integrations/jewish_calendar/) integration (required).** Set its location to your home, since lighting times are calculated for that location. The automation uses:
  - `calendar.jewish_calendar_yearly_events` to find the Chanukah dates
  - `sensor.jewish_calendar_upcoming_shabbat_candle_lighting`
  - `sensor.jewish_calendar_upcoming_shabbat_havdalah`
- **The menorah**, adopted in Home Assistant through ESPHome.
- *Optional:* an Amazon Echo through the **Alexa Devices** integration, to play music.
- *Optional:* a smart switch or plug for extra party lights during the song.
 
### Install
 
1. In Home Assistant go to **Settings → Automations & Scenes → Create Automation → Edit in YAML**.
2. Paste the contents of `HomeAssistantAutomation.yaml`.
3. Replace the entity IDs in the automation with your own. The IDs Home Assistant gives the menorah depend on your device name and the area you assign it to, so check yours under **Settings → Devices & Services → ESPHome → Menorah**. The automation refers to:
 
   | In the automation (example ID) | Replace with |
   |---|---|
   | `light.menorah_candle_1` … `light.menorah_candle_8` | Your menorah's Candle 1–8 lights |
   | `light.menorah_shamash` | Your menorah's Shamash light |
   | `media_player.kitchen_echo` and the Alexa `device_id` | Your Echo (optional) |
   | `switch.party_lights` | Your party-lights switch or plug (optional) |
4. Save. If you don't want music or party lights, delete the steps from `alexa_devices.send_text_command` through the end of the song block.
 
---
 
## Lighting behavior
 
### When it lights
 
Each night of Chanukah is the evening *before* that Chanukah day. The automation checks the Jewish Calendar every evening, and if tomorrow is day *N* of Chanukah, tonight is night *N*.
 
| Evening | Lighting time |
|---|---|
| Sunday – Thursday | **Sunset** |
| Friday | **Shabbat candle-lighting time.** Chanukah candles are lit *before* the Shabbat candles. |
| Saturday | **Havdalah time.** Chanukah candles are lit *after* Shabbat ends. |
 
Nothing happens on evenings outside Chanukah.
 
### The lighting sequence
 
On each night of Chanukah:
 
1. **5 minutes before lighting time,** the whole menorah turns off so each night starts fresh.
2. **At lighting time,** the **Shamash** lights first.
3. Then the candles light one at a time, **5 seconds apart, newest candle first**. Candles are added from right to left each night and lit from left to right, so on night *N* the order is Candle *N*, then *N*−1, down to Candle 1.
 
   | Night | Order after the Shamash |
   |---|---|
   | 1 | Candle 1 |
   | 2 | Candle 2 → 1 |
   | 4 | Candle 4 → 3 → 2 → 1 |
   | 8 | Candle 8 → 7 → … → 1 (about 40 seconds) |
 
4. All candles use the current **All Candles Color** and **Candle Flicker** settings.
5. *(Optional)* Once the last candle is lit, the Kitchen Echo plays **"Happy Hanukkah" by Matisyahu**. The party lights turn on when the song starts and off when it ends, with a 6-minute safety shutoff. If the song never starts, the party lights stay off. A failed music step never stops the candles from lighting.
 
### After Chanukah
 
At the lighting time on the last day of Chanukah, the menorah turns off and stays off.
 
### Turning it off at night
 
The automation doesn't turn the candles off at bedtime. Use the **All Candles** switch, or add your own automation for that.
 
---
 
## Notes and troubleshooting
 
- **Party lights lag the music.** The Alexa Devices integration reports playback changes about 30–45 seconds late, so the party lights come on a little after the song starts and go off a little after it ends. The automation waits up to 2 minutes for the song to start.
- **Signal levels.** The ESP32-C3 sends 3.3 V data to LEDs powered from 5 V. That works with these NeoPixel buttons, as it does in Adafruit's original QT Py build. If you see flicker or wrong colors with long wires, add a 74AHCT125 level shifter.
- **Testing.** Today's night is worked out from the calendar, so the automation does nothing outside Chanukah. To test, copy the lighting steps into a script with `night` set to a fixed number.
 
---
 
## Credits
 
- Hardware design, 3D models and the original CircuitPython project: [Adafruit NeoPixel Menorah](https://learn.adafruit.com/neopixel-menorah) by Ruiz Brothers and Liz Clark.
- Firmware: [ESPHome](https://esphome.io).
- Calendar data: the Home Assistant [Jewish Calendar](https://www.home-assistant.io/integrations/jewish_calendar/) integration.
 
- Written with AI assistance using Claude
 
