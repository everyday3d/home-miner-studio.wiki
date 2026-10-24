# ☀️ Energy Dashboard & Solar Automations

Home cryptocurrency miners are continuous electrical loads. Home Miner Studio bridges your mining fleet directly into Home Assistant's native **Energy Dashboard** and automation ecosystem, allowing you to optimize mining against rooftop solar production, battery storage, and dynamic grid tariffs.

---

## ⚡ 1. Native Home Assistant Energy Dashboard Setup

Every configured miner automatically creates standard power and energy tracking entities compliant with Home Assistant standards:

| Entity ID | Device Class | State Class | Unit | Description |
|:---|:---:|:---:|:---:|:---|
| `sensor.<miner>_power` | `power` | `measurement` | `W` | Real-time wattage draw measured directly by the ASIC controller or buck converter. |
| `sensor.<miner>_total_energy` | `energy` | `total_increasing` | `kWh` | High-precision cumulative electrical energy consumed across the lifetime of the integration. |
| `sensor.<miner>_daily_power_cost` | `monetary` | `total` | `USD` | Real-time estimated daily electricity cost factoring in your active utility tariff. |

### Adding to Home Assistant Energy Dashboard:
1. Navigate to **Settings** > **Dashboards** > **Energy**.
2. Scroll to **Individual Devices** and click **Add Device**.
3. In the dropdown, select your miner's energy entity:
   ```text
   sensor.<miner>_total_energy
   ```
4. Click **Save**. Your miners will now appear in your daily, weekly, and monthly energy consumption charts alongside your heat pumps and EV chargers!

---

## ☀️ 2. Solar Curtailment Automations

Home Miner Studio includes a dedicated **Solar Curtailment Engine** designed to automatically modulate miner power draw based on rooftop solar inverter production:

### Service: `home_miner_studio.apply_solar_curtailment`
Supports four discrete curtailment modes:
- **`eco`**: Throttles AxeOS hardware to low clock frequencies (`425 MHz @ 1100 mV`), reducing power consumption by up to 45%.
- **`standard`**: Returns hardware to nominal factory clock frequencies (`500 MHz @ 1150 mV`).
- **`turbo`**: Overclocks hardware (`550 MHz @ 1250 mV`) to capture maximum hashrate during midday solar peaks.
- **`pause`**: Halts hashing execution completely without cutting power to the ESP32 controller.

### Automated Curtailment Blueprint:
```yaml
alias: "Crypto Mining — Solar Inverter Power Curtailment"
description: "Automatically shift mining power profiles based on net solar export"
trigger:
  - platform: numeric_state
    entity_id: sensor.envoy_current_net_power
    below: -200 # Exporting more than 200W to the grid
    for:
      minutes: 2
    id: "solar_surplus"
  - platform: numeric_state
    entity_id: sensor.envoy_current_net_power
    above: 50 # Importing power from the grid
    for:
      minutes: 2
    id: "grid_import"
action:
  - choose:
      - conditions:
          - condition: trigger
            id: "solar_surplus"
        sequence:
          - service: home_miner_studio.apply_solar_curtailment
            data:
              mode: "turbo"
      - conditions:
          - condition: trigger
            id: "grid_import"
        sequence:
          - service: home_miner_studio.apply_solar_curtailment
            data:
              mode: "eco"
```

---

## 🔋 3. Home Battery Storage Protection (Powerwall / Enphase)

If your home has a residential battery storage system (Tesla Powerwall, Enphase 5P, Sonnen, etc.), you can prevent miners from draining your stored household backup energy overnight:

```yaml
alias: "Crypto Mining — Battery Storage Protection"
description: "Throttle miners to Eco when home battery drops below 50%"
trigger:
  - platform: numeric_state
    entity_id: sensor.powerwall_battery_level
    below: 50
action:
  - service: home_miner_studio.apply_solar_curtailment
    data:
      mode: "eco"
  - service: notify.mobile_app_phone
    data:
      title: "🔋 Miner Throttled"
      message: "Home battery is below 50%. Mining fleet throttled to Eco mode."
```

---

## 🔌 4. Smart Plug Emergency Thermal Watchdogs

Pair your miner with a Zigbee, Z-Wave, or Matter smart plug (Shelly, Sonoff, Kasa, Aqara) to create an automated hardware kill switch in case of fan failure or ambient overheating:

```yaml
alias: "Crypto Miner — Emergency Overheat Killswitch"
trigger:
  - platform: numeric_state
    entity_id: sensor.living_room_bitaxe_temperature
    above: 78
action:
  - service: switch.turn_off
    target:
      entity_id: switch.living_room_bitaxe_smart_plug
  - service: notify.mobile_app_phone
    data:
      title: "🚨 EMERGENCY: Miner Overheat!"
      message: "Living Room Bitaxe reached 78°C! Power cut immediately to prevent hardware damage."
```
