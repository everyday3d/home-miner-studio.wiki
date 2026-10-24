# 🛋️ Canaan Avalon Nano 3S Guide

The **Canaan Avalon Nano 3S** is a unique quiet living-room space heater and Bitcoin miner delivering up to 6.0 TH/s while warming your space with customizable ambient RGB lighting. Home Miner Studio provides native, real-time control for all Avalon Nano capabilities.

---

## 🔌 Connection & Protocol

- **Protocol**: Raw TCP socket CGMiner RPC.
- **Default Port**: `4028`
- **Firmware Commands**: Home Miner Studio communicates with Avalon Nano firmware using native CGMiner socket commands (`summary`, `stats`, `pools`, `ascset`).
- **No Cloud Required**: 100% controlled over your local Wi-Fi network without the Canaan mobile app or cloud account.

---

## 🔥 1. Work Modes & Thermal Heating

The Avalon Nano 3S features three distinct hardware operating modes, selectable directly from the dashboard card or via `select.<miner>_work_mode`:

| Work Mode | Hardware Level | Target Hashrate | Power Draw | Heat Output | Recommended Scenario |
|:---|:---:|:---:|:---:|:---:|:---|
| 🍃 **Low** | `Level 0` | ~3.5 – 4.0 TH/s | ~80 – 100 W | Gentle Warmth | Bedroom, quiet office desk, or night mode. |
| ⚡ **Mid** | `Level 1` | ~4.5 – 5.0 TH/s | ~100 – 120 W | Moderate Heat | Balanced 24/7 heating during fall/spring. |
| 🔥 **High** | `Level 2` | ~5.5 – 6.0 TH/s | ~130 – 145 W | Maximum Heat | Cold winter days, living room heating, solar surplus. |

---

## 🌀 2. Mode-Linked Fan Management

One of the standout innovations in Home Miner Studio is **Persistent Mode-Linked Fan Control**. 

Because Canaan firmware defaults to a generic fan curve that can sound loud in quiet living spaces, Home Miner Studio allows you to define custom target fan speeds for each individual work mode:

- **Low Mode Fan Duty**: e.g. `25%` (Whisper quiet)
- **Mid Mode Fan Duty**: e.g. `40%`
- **High Mode Fan Duty**: e.g. `65%`

### Automatic Hardware Synchronization:
Whenever the miner transitions to a new work mode — whether triggered via **Home Assistant**, an automation, or a user pressing the physical button on the front of the Nano — Home Miner Studio instantly detects the mode change and reapplies your configured fan duty.

*You can configure these per-mode fan duties in the miner's **Edit / Options Flow** in Home Assistant or directly in the card's Controls modal.*

---

## 🌈 3. Ambient RGB Halo Lighting

The Avalon Nano 3S features an integrated multi-element RGB LED halo behind the front intake grille. Home Miner Studio exposes this as a native Home Assistant **`light`** entity (`light.<miner>_led_light`):

- **Power State**: Turn the light on or off.
- **Color Picker**: Select any 24-bit RGB color.
- **Brightness**: Smoothly dim from 5% to 100%.
- **Color Temperature**: Adjust warm/cool white balance.

### Creative Home Assistant Lighting Automations:
You can sync the halo light with your home's smart lights, room occupancy, or Bitcoin price milestones:

```yaml
alias: "Avalon Nano — Sync Ambient Light with Solar Production"
description: "Turn Avalon halo green when solar export is active, gold when neutral"
trigger:
  - platform: numeric_state
    entity_id: sensor.solar_export_power
    above: 100
    id: "solar_positive"
  - platform: numeric_state
    entity_id: sensor.solar_export_power
    below: 0
    id: "solar_neutral"
action:
  - choose:
      - conditions:
          - condition: trigger
            id: "solar_positive"
        sequence:
          - service: light.turn_on
            target:
              entity_id: light.living_room_avalon_led_light
            data:
              rgb_color: [0, 229, 255] # Cyan glow
              brightness: 200
      - conditions:
          - condition: trigger
            id: "solar_neutral"
        sequence:
          - service: light.turn_on
            target:
              entity_id: light.living_room_avalon_led_light
            data:
              rgb_color: [251, 191, 36] # Warm Bitcoin Gold
              brightness: 100
```

---

## 🌡️ Thermostat Integration (Smart Room Heating)

Turn your Avalon Nano into an automated space heater that heats your room while mining Bitcoin:

```yaml
alias: "Living Room — Smart Bitcoin Space Heater"
description: "Ramp up Avalon Nano to High when room temp drops, throttle to Low when cozy"
trigger:
  - platform: numeric_state
    entity_id: sensor.living_room_temperature
    below: 19.5
    id: "too_cold"
  - platform: numeric_state
    entity_id: sensor.living_room_temperature
    above: 21.5
    id: "warm_enough"
action:
  - choose:
      - conditions:
          - condition: trigger
            id: "too_cold"
        sequence:
          - service: select.select_option
            target:
              entity_id: select.living_room_avalon_work_mode
            data:
              option: "High"
      - conditions:
          - condition: trigger
            id: "warm_enough"
        sequence:
          - service: select.select_option
            target:
              entity_id: select.living_room_avalon_work_mode
            data:
              option: "Low"
```
