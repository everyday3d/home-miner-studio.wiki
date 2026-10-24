# ⚡ AxeOS Tuning & Overclocking Guide

Home Miner Studio provides native, real-time frequency and voltage tuning for **Bitaxe Supra**, **Bitaxe Gamma**, and **NerdQaxe** miners running open-source **AxeOS** firmware.

---

## 🎛️ Preset Power Profiles

AxeOS miners can be toggled instantly between preset performance profiles using the dashboard controls modal or the Home Assistant `select` entity (`select.<miner>_profile`):

| Profile | Target Frequency | Core Voltage | Typical Hashrate (BM1366) | Power Consumption | Efficiency | Recommended Use Case |
|:---|:---:|:---:|:---:|:---:|:---:|:---|
| 🍃 **Eco** | `425 MHz` | `1100 mV` | ~1.35 TH/s | ~12 – 14 W | ~10.0 J/TH | Whisper-quiet bedroom operation, battery backup power, or low solar periods. |
| ⚡ **Standard** | `500 MHz` | `1150 mV` | ~1.65 TH/s | ~16 – 18 W | ~10.5 J/TH | Default factory spec: balanced thermals, optimal acoustics, and 24/7 reliability. |
| 🔥 **Turbo** | `550 MHz` | `1250 mV` | ~1.95 TH/s | ~22 – 26 W | ~12.5 J/TH | Maximum hashrate: active cooling required, ideal during excess solar generation. |
| 🛠️ **Custom** | *Manual* | *Manual* | *Variable* | *Variable* | *Variable* | Automatically engaged whenever frequency or voltage sliders are adjusted manually. |

---

## 🎚️ Interactive Tuning Sliders

Opening the **Controls** (`🎛️`) modal on any AxeOS rig card reveals live hardware tuning sliders:

### 1. Core Frequency Slider (`number.<miner>_core_frequency`)
- **Range**: `200 MHz` to `800 MHz` (step: `25 MHz`).
- Adjusts the ASIC clock multiplier. Changes take effect on the miner immediately without a reboot.

### 2. Core Voltage Slider (`number.<miner>_core_voltage`)
- **Range**: `900 mV` to `1400 mV` (step: `25 mV`).
- Adjusts the digital step-down buck regulator delivering power to the ASIC core.

> [!WARNING]
> **Thermal Warning**: Core voltages exceeding `1300 mV` require high-airflow 5V fans (e.g. Noctua NF-A4x20 5V PWM) and a high-efficiency power supply. Always monitor VR and Core temperatures when pushing beyond `550 MHz`.

---

## 🌡️ Thermal & Voltage Regulator Limits

AxeOS hardware reports two critical temperature sensors:

1. **ASIC Core Temp (`sensor.<miner>_temperature`)**:
   - **Nominal**: `50°C` – `65°C`
   - **Warm**: `66°C` – `72°C` (Card displays amber indicator)
   - **Critical**: `> 75°C` (AxeOS thermal throttle initiates automatically)
2. **Voltage Regulator Temp (`sensor.<miner>_vr_temperature`)**:
   - Located on the onboard buck converter (TI TPS40305 / similar).
   - **Safe Max**: `< 85°C`. If your VR exceeds `90°C`, increase fan speed or reduce core voltage.

---

## 🤖 Automations: Smart Dynamic Overclocking

Because frequency, voltage, and profiles are exposed as native Home Assistant entities, you can build smart solar and thermal automations.

### Example 1: Solar Overclocking Automation
Switch to **Turbo** when excess solar export exceeds 500W, and revert to **Eco** when importing from the grid:

```yaml
alias: "Crypto Miner — Dynamic Solar Tuning"
description: "Overclock Bitaxe when solar export is high, throttle when grid import starts"
trigger:
  - platform: numeric_state
    entity_id: sensor.solar_export_power
    above: 500
    id: "excess_solar"
  - platform: numeric_state
    entity_id: sensor.grid_import_power
    above: 100
    id: "grid_import"
action:
  - choose:
      - conditions:
          - condition: trigger
            id: "excess_solar"
        sequence:
          - service: home_miner_studio.set_axeos_profile
            data:
              profile: "Turbo"
              host: "192.168.1.91"
      - conditions:
          - condition: trigger
            id: "grid_import"
        sequence:
          - service: home_miner_studio.set_axeos_profile
            data:
              profile: "Eco"
              host: "192.168.1.91"
```

### Example 2: Emergency Thermal Throttling
Automatically step down frequency if ambient room temperatures climb on hot summer afternoons:

```yaml
alias: "Crypto Miner — Thermal Protection Watchdog"
trigger:
  - platform: numeric_state
    entity_id: sensor.living_room_bitaxe_temperature
    above: 72
action:
  - service: home_miner_studio.set_axeos_profile
    data:
      profile: "Eco"
      host: "192.168.1.91"
  - service: notify.mobile_app_phone
    data:
      title: "🔥 Bitaxe Thermal Throttle"
      message: "Living Room Bitaxe reached 72°C. Power profile switched to Eco."
```
