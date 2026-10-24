# ⚙️ Home Assistant Services & REST API Reference

Home Miner Studio provides a comprehensive programmatic API interface via native Home Assistant Services and authenticated REST endpoints.

---

## 🛠️ 1. Home Assistant Services

All services are registered under the `home_miner_studio` domain and can be triggered via Automations, Scripts, or Developer Tools.

### `home_miner_studio.apply_solar_curtailment`
Adjusts miner performance profiles or power states based on solar availability.
- **`mode`** *(string, required)*: `eco`, `standard`, `turbo`, or `pause`.
- **`host`** *(string, optional)*: Target miner IP. If omitted, applies to all configured miners.

### `home_miner_studio.set_axeos_tuning`
Manually adjusts frequency multiplier and core voltage on AxeOS hardware.
- **`frequency`** *(positive int, required)*: ASIC core frequency in MHz (e.g. `525`).
- **`core_voltage`** *(positive int, required)*: Core voltage in millivolts (e.g. `1200`).
- **`host`** *(string, optional)*: Target miner IP.

### `home_miner_studio.set_axeos_profile`
Applies a preset performance profile to AxeOS hardware.
- **`profile`** *(string, required)*: `Eco`, `Standard`, or `Turbo`.
- **`host`** *(string, optional)*: Target miner IP.

### `home_miner_studio.switch_stratum`
Switches the active stratum mining pool and payout credentials on the fly.
- **`stratum_url`** *(string, required)*: Hostname of pool (e.g. `stratum.heliospool.com`).
- **`stratum_port`** *(port, required)*: Port number (e.g. `3333`).
- **`stratum_user`** *(string, optional)*: Worker name or wallet address.
- **`stratum_password`** *(string, optional, default "x")*: Worker password.
- **`coin`** *(string, optional)*: Target coin symbol (e.g. `BTC`, `WOJAK`).
- **`host`** *(string, optional)*: Target miner IP.

### `home_miner_studio.reboot_miner`
Reboots the miner controller hardware (ESP32 on Bitaxe/NerdMiner, or ascset reboot on Avalon).
- **`host`** *(string, optional)*: Target miner IP.

### `home_miner_studio.restart_mining`
Restarts the hashing process without cycling controller power.
- **`host`** *(string, optional)*: Target miner IP.

### `home_miner_studio.add_miner`
Registers a new miner configuration entry programmatically.
- **`host`** *(string, required)*: Miner IP address.
- **`name`** *(string, optional)*: Friendly name.
- **`miner_type`** *(string, optional, default "bitaxe")*: Hardware class.
- **`port`** *(port, optional, default 80)*: Management port.
- **`coin`** *(string, optional, default "BTC")*: Target coin.
- **`pool_provider`** *(string, optional, default "none")*: Pool type.
- **`pool_wallet`** *(string, optional)*: Payout wallet or worker name.
- **`pool_token`** *(string, optional)*: Pool API key or observer token.
- **`electricity_rate_sensor`** *(string, optional)*: Entity ID of tariff sensor.
- **`scan_interval`** *(positive int, optional, default 30)*: Polling period in seconds.

### `home_miner_studio.edit_miner`
Updates parameters on an existing miner entry.
- **`host`** *(string, optional)*: Host IP matching target miner.
- **`entry_id`** *(string, optional)*: HA config entry ID.
- *(Accepts all configuration fields from add_miner)*.

### `home_miner_studio.delete_miner`
Removes a miner and unloads all its associated entities from Home Assistant.
- **`host`** *(string, optional)*: Target miner IP.
- **`entry_id`** *(string, optional)*: Config entry ID.

### `home_miner_studio.bust_card_cache`
Forces Home Assistant's in-memory Lovelace resource cache to bump with a fresh timestamp query string.

---

## 🌐 2. Custom REST API Endpoints

All endpoints are hosted directly by Home Assistant Core HTTP server and require standard Home Assistant authentication headers:
```http
Authorization: Bearer <HA_ACCESS_TOKEN>
```

| Method | Endpoint | Admin Required | Description |
|:---:|:---|:---:|:---|
| **GET** | `/api/home_miner_studio/market?coins=BTC,BCH,WOJAK` | ❌ No | Returns live prices, 24h change %, and multi-timeframe historical series for queried coins. |
| **GET** | `/api/home_miner_studio/miners` | 🔒 **Yes** | Returns array of all configured miners with hardware types, endpoints, and boolean `has_pool_token`. |
| **POST** | `/api/home_miner_studio/miners` | 🔒 **Yes** | Creates a new miner configuration entry. |
| **PATCH** | `/api/home_miner_studio/miners` | 🔒 **Yes** | Updates an existing miner configuration entry. |
| **DELETE** | `/api/home_miner_studio/miners` | 🔒 **Yes** | Removes a miner entry. |
| **GET** | `/api/home_miner_studio/discover` | 🔒 **Yes** | Scans local LAN `/24` subnet for responsive AxeOS (Port 80) and CGMiner RPC (Port 4028) hardware. |
| **POST** | `/api/home_miner_studio/import` | 🔒 **Yes** | Triggers auto-import of all discovered hardware into Home Assistant. |
| **GET** | `/api/home_miner_studio/backup` | 🔒 **Yes** | Exports complete fleet configuration as downloadable JSON file attachment. |
| **POST** | `/api/home_miner_studio/restore` | 🔒 **Yes** | Restores fleet configuration from JSON payload with optional merge mode. |

---

## 📊 3. Entity Registry Platform Reference

| Domain | Entity Suffix | Typical Entity ID | Device Class | State Class | Unit |
|:---|:---|:---|:---:|:---:|:---:|
| `sensor` | `_hashrate_ths` | `sensor.bitaxe_hashrate` | — | `measurement` | `TH/s` |
| `sensor` | `_power` | `sensor.bitaxe_power` | `power` | `measurement` | `W` |
| `sensor` | `_total_energy` | `sensor.bitaxe_total_energy` | `energy` | `total_increasing` | `kWh` |
| `sensor` | `_temperature` | `sensor.bitaxe_temperature` | `temperature` | `measurement` | `°C` |
| `sensor` | `_vr_temperature` | `sensor.bitaxe_vr_temperature` | `temperature` | `measurement` | `°C` |
| `sensor` | `_fan_speed` | `sensor.bitaxe_fan_speed` | — | `measurement` | `RPM` |
| `sensor` | `_shares_accepted` | `sensor.bitaxe_shares_accepted` | — | `total_increasing` | `shares` |
| `sensor` | `_best_difficulty` | `sensor.bitaxe_best_difficulty` | — | `measurement` | `diff` |
| `sensor` | `_daily_power_cost` | `sensor.bitaxe_daily_power_cost` | `monetary` | `total` | `USD` |
| `binary_sensor` | `_health` | `binary_sensor.bitaxe_health` | `problem` | — | — |
| `binary_sensor` | `_pool_status` | `binary_sensor.bitaxe_pool_status` | `connectivity` | — | — |
| `number` | `_core_frequency` | `number.bitaxe_core_frequency` | `frequency` | — | `MHz` |
| `number` | `_core_voltage` | `number.bitaxe_core_voltage` | `voltage` | — | `mV` |
| `select` | `_profile` | `select.bitaxe_profile` | — | — | — |
| `button` | `_reboot` | `button.bitaxe_reboot` | `restart` | — | — |
| `light` | `_led_light` | `light.avalon_led_light` | — | — | — |
