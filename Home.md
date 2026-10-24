# ⚡ Home Miner Studio Wiki

Welcome to the official **Home Miner Studio** documentation wiki!

[![Release v0.7.10](https://img.shields.io/badge/Release-v0.7.10%20(Official)-00e676?style=flat-square&logo=github)](https://github.com/everyday3d/home-miner-studio/releases/latest)
[![HACS Custom](https://img.shields.io/badge/HACS-Custom%20Integration-orange.svg?style=flat-square)](https://hacs.xyz)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.1%2B-blue.svg?style=flat-square&logo=home-assistant)](https://www.home-assistant.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://github.com/everyday3d/home-miner-studio/blob/main/LICENSE)

**Home Miner Studio** is a unified, privacy-first Home Assistant custom integration and interactive Lovelace dashboard designed specifically for home cryptocurrency miners. It bridges local ASIC, micro-miner (Bitaxe, NerdMiner, NerdQaxe), and living room hardware telemetry directly into Home Assistant's native entity registry, energy dashboards, and solar automations.

---

## 🧭 Wiki Table of Contents

| Section | Description | Key Documentation |
|:---|:---|:---|
| **🚀 Getting Started** | Installation, Lovelace setup, and onboarding your first ASIC. | [Getting Started](Getting-Started) |
| **🛠️ Hardware Guides** | Telemetry, ports, and protocols across all supported mining rigs. | [Supported Hardware Matrix](Supported-Hardware)<br>• [AxeOS Tuning & Overclocking](AxeOS-Tuning-&-Overclocking)<br>• [Canaan Avalon Nano Guide](Canaan-Avalon-Nano-Guide) |
| **🏊 Mining & Stratum** | Multi-pool monitoring, particle block visualizer, solo lottery odds, and real-time yield. | [Mining Pools & Stratum Switcher](Mining-Pools-&-Stratum-Switching)<br>• [Live Stratum Particle Pipeline](Live-Stratum-Particle-Pipeline)<br>• [Solo Block Lottery Radar & Audio](Solo-Lottery-Radar-&-Acoustics)<br>• [Multi-Coin Live Yield Matrix](Multi-Coin-Yield-Matrix) |
| **🎮 Features & Management** | Gamified XP progression, fleet backups, and solar curtailment automations. | [RPG Progression & Trophy Room](RPG-Progression-&-Trophy-Room)<br>• [Fleet Backup & Restore](Fleet-Backup-&-Restore)<br>• [Energy & Solar Automations](Energy-Dashboard-&-Solar-Automations) |
| **📚 Technical Reference** | Complete entity reference, HA services, REST APIs, and troubleshooting. | [Services & API Reference](API-&-Service-Reference)<br>• [Troubleshooting & FAQ](Troubleshooting-&-FAQ) |

---

## 🌟 Core Architecture Principles

1. **🔒 100% Local-LAN & Privacy-First**:
   All hardware telemetry and control signals communicate directly over your local network:
   - **Port 80 (HTTP / REST)** for AxeOS (Bitaxe, NerdQaxe) and NerdMiner.
   - **Port 4028 (TCP Socket RPC)** for CGMiner, Canaan Avalon, MicroBT Whatsminer, and Bitmain Antminer.
   No telemetry, pool tokens, or passwords are ever forwarded to third-party cloud servers.

2. **⚡ Native Home Assistant Integration**:
   - Clean entity platforms: `sensor` (Hashrate, Power, Energy, Temperatures, Voltages, Best Shares), `binary_sensor` (Rig Health, Overheat, Pool Alive), `number` (Frequency & Voltage tuning sliders), `select` (Power presets & work modes), `switch` (Mining pause/resume), `button` (Reboot & restart), and `light` (Avalon RGB halos).
   - Seamless compatibility with Home Assistant Energy Dashboard (`device_class: power` & `energy`).

3. **🎨 Stitch Aero-Glass Luminous Design**:
   - Glassmorphic aero-glass dashboard with high-contrast neon accents, radial SVG gauges, tactile sliders, and zero-page-scroll tab navigation.
   - 3 customizable instrument cluster aesthetics: **GT Chronometer Cluster**, **Dark Extruded Glass**, and **Bright Frosted Glass**.

4. **🛡️ Strict Security & RBAC Enforcement**:
   - Compliant with Home Assistant Core security standards. All sensitive endpoints (backups, restores, fleet provisioning, and hardware mutations) strictly enforce Admin RBAC (`request["hass_user"].is_admin`).
   - Zero credential leakage and complete HTML entity sanitization (`escapeHtml()`) across all dynamic frontend templates.

---

## 🚀 Quick Launch Links

- **New Users**: Follow the [Getting Started Guide](Getting-Started) to install the integration via HACS and add the dashboard card.
- **Hardware Owners**: Check [Supported Hardware](Supported-Hardware) for setup tips specific to your Bitaxe, Canaan Avalon, or NerdMiner.
- **Troubleshooting**: Visit [Troubleshooting & FAQ](Troubleshooting-&-FAQ) if your miner shows as offline or subnet scan fails.
