# 🛠️ Supported Hardware Matrix & Setup Guides

Home Miner Studio supports the complete spectrum of modern cryptocurrency mining hardware — from ultra-quiet open-source desktop lottery gadgets to industrial megawatt hashboards.

---

## 📊 Hardware Compatibility Matrix

| Hardware Architecture | Hardware Class | Hashrate Range | Power Draw | Efficiency | Noise Level | Protocol & Port | Native HA Preset | Custom Vector Icon |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| **Bitaxe Supra / Gamma** | Open-Hardware Desk Solo | 1.2 – 2.5 TH/s | 14 – 26 W | 18.5 J/TH | 🔇 22 dB (Whisper) | AxeOS HTTP (Port 80) | `type: bitaxe` | `miner:bitaxe` |
| **NerdQaxe (Quad-ASIC)** | Open-Hardware Quad Solo | 2.0 – 4.8 TH/s | 50 – 110 W | 20.0 J/TH | 🔇 28 dB (Quiet Desk) | AxeOS HTTP (Port 80) | `type: nerdqaxe` | `miner:nerdqaxe` |
| **Canaan Avalon Nano 3S** | Living Room Space Heater | 4.5 – 6.0 TH/s | 100 – 140 W | 24.0 J/TH | 🔇 34 dB (Quiet Room) | CGMiner RPC (Port 4028) | `type: cgminer_rpc` | `miner:avalon` |
| **NerdMiner v2 / NerdAxe** | Micro Desk Art Lottery Rig | 78 KH/s – 500 GH/s | 1.5 – 12 W | Passive Thermal | 🔇 0 dB (Silent) | NerdMiner HTTP (Port 80) | `type: nerdminer` | `miner:nerdminer` |
| **FutureBit Apollo II** | Full Bitcoin Node + ASIC | 6.0 – 10.0 TH/s | 125 – 220 W | 21.0 J/TH | 🔇 28 dB (Quiet Desk) | Apollo OS HTTP (Port 80) | `type: futurebit` | `miner:futurebit` |
| **Lucky Miner LV06 / LV08** | Compact Desk Solo ASIC | 500 GH/s – 1.2 TH/s | 13 – 28 W | 25.0 J/TH | 🔇 25 dB (Whisper) | LuckyOS HTTP (Port 80) | `type: luckyminer` | `miner:luckyminer` |
| **MicroBT Whatsminer (M30/M50)** | Industrial High-Throughput | 100 – 120 TH/s | 3100 – 3400 W | 31.0 J/TH | 🔊 75 dB (Server Room) | BT-Miner RPC (Port 4028) | `type: whatsminer` | `miner:whatsminer` |
| **Bitmain Antminer (S19/S21)** | Global Standard ASIC Rig | 110 – 200 TH/s | 3250 – 3500 W | 17.5 J/TH | 🔊 75 dB (Server Room) | Braiins / Stock RPC (Port 4028) | `type: antminer` | `miner:antminer` |

---

## 🛠️ Detailed Hardware Profiles

### ⚡ 1. Bitaxe Supra & Gamma (BM1366 / BM1370)
* **Architecture**: Open-source single-ASIC board developed by Skot9000 & the open hardware mining community.
* **Communication**: Direct AxeOS REST HTTP endpoints on Port 80 (`/api/system/info`, `/api/system`, `/api/system/restart`).
* **Home Assistant Capabilities**:
  - Live frequency (`MHz`) and core voltage (`mV`) tuning sliders with tactile feedback.
  - Power profiles (`Eco`, `Standard`, `Turbo`, `Custom`).
  - Voltage regulator thermal telemetry (`vr_temp_c`) and chassis fan tachometer (`fan_rpm`).
  - 1-Click Stratum pool switching without logging into the AxeOS web GUI.
* *See detailed tuning guide*: [AxeOS Tuning & Overclocking](AxeOS-Tuning-&-Overclocking)

### 🎛️ 2. NerdQaxe (Quad-ASIC BM1366 / BM1368 / BM1370)
* **Architecture**: Open-hardware quad-ASIC desktop powerhouse combining 4 BM13xx chips on a single die cluster with an ESP32-S3.
* **Communication**: AxeOS REST HTTP on Port 80.
* **Home Assistant Capabilities**:
  - Unified multi-chip telemetry aggregating hashrates up to 4.8 TH/s.
  - Interactive frequency and voltage overclocking with automatic power profile inference.
  - Dynamic input voltage and current draw sensors.

### 🛋️ 3. Canaan Avalon Nano 3S
* **Architecture**: Dual-purpose quiet room heating appliance featuring customizable ambient RGB lighting halos and high-efficiency Canaan ASICs.
* **Communication**: Raw TCP socket CGMiner RPC protocol on Port 4028 (`summary`, `stats`, `pools`, `ascset`).
* **Home Assistant Capabilities**:
  - 3 work modes: **Low** (Quiet heat), **Mid** (Balanced), and **High** (Max hashrate).
  - Per-work-mode persistent fan percentage overrides.
  - Full RGB color picker and brightness slider for the ambient lighting halo.
* *See detailed guide*: [Canaan Avalon Nano Guide](Canaan-Avalon-Nano-Guide)

### 👓 4. LilyGO NerdMiner v2 & NerdAxe
* **Architecture**: The viral ESP32-S3 open-source solo Bitcoin lottery miner.
* **Communication**: HTTP REST on Port 80 (`/api/stats`).
* **Home Assistant Capabilities**:
  - Tracks valid nonces, session uptime, and accepted difficulty shares.
  - Lightweight polling mode with zero fan noise.

### 🚀 5. FutureBit Apollo II
* **Architecture**: High-efficiency desktop Bitcoin ASIC paired with an onboard ARM computer running a full Bitcoin Core node and local block explorer.
* **Communication**: Apollo OS API on Port 80.
* **Home Assistant Capabilities**:
  - Hash performance and system temperature monitoring.
  - Bitcoin Core node synchronization and block height tracking.

### 🍀 6. Lucky Miner LV06 & LV08
* **Architecture**: Micro-ASIC appliances powered by BM1366 chips with built-in color displays and whisper-quiet cooling.
* **Communication**: LuckyOS HTTP on Port 80.
* **Home Assistant Capabilities**:
  - Telemetry for intake/exhaust thermals, hashboard yields, and power consumption.

### 🏭 7. MicroBT Whatsminer & Bitmain Antminer
* **Architecture**: Industrial high-throughput ASIC hardware designed for datacenters and farm deployments.
* **Communication**: Raw TCP socket CGMiner RPC protocol on Port 4028.
* **Home Assistant Capabilities**:
  - Multi-chain hashboard temperatures (PCB and chip dies).
  - Twin 6,000 RPM fan tachometers.
  - Hardware error counts (`hw_errors`) and failover pool connectivity.
  - Remote process restart without power cycling.

---

## 🎨 Native Machine Art Iconset

Home Miner Studio injects a handcrafted machine art vector iconset directly into Home Assistant's icon registry under the `miner:` prefix:

- `miner:fleet` — Crossed pickaxes with cypherpunk lattice.
- `miner:bitaxe` — Official Bitaxe dual-faceted pickaxe silhouette.
- `miner:nerdqaxe` — Quad 2x2 ASIC die cluster with cypherpunk core.
- `miner:avalon` — Canaan Avalon stylized dual-wing emblem.
- `miner:nerdminer` — LilyGO T-Display board with cypherpunk glasses.
- `miner:futurebit` — Apollo multi-blade turbine intake.
- `miner:luckyminer` — Lucky Miner four-leaf clover.
- `miner:whatsminer` — MicroBT dual-barrel aerodynamic chassis.
- `miner:antminer` — Bitmain APW12 server rack chassis.

You can use these icons anywhere across Home Assistant in standard Lovelace cards using `icon: miner:bitaxe`!
