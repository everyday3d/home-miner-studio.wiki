# 🚀 Getting Started with Home Miner Studio

This guide covers installing Home Miner Studio, adding the Lovelace dashboard card, discovering your miners, and configuring utility rate tracking.

---

## 📋 Prerequisites

- **Home Assistant 2024.1.0** or newer.
- **HACS (Home Assistant Community Store)** installed.
- Mining rigs connected to your local network (Bitaxe, Canaan Avalon, NerdMiner, etc.).

---

## 📥 1. Installation via HACS

### Step 1: Add Custom Repository (if not yet in default HACS)
1. In Home Assistant, open **HACS** > **Integrations**.
2. Click the three dots (`⋮`) in the top right corner and select **Custom repositories**.
3. Fill in the fields:
   - **Repository**: `https://github.com/everyday3d/home-miner-studio`
   - **Type**: `Integration`
4. Click **Add**.

### Step 2: Download the Integration
1. Search for **Home Miner Studio** in the HACS integrations list.
2. Click **Download**, select the latest release (`v0.7.10` or newer), and confirm.
3. Restart Home Assistant Core (**Settings** > **System** > **Restart**).

---

## 🖥️ 2. Lovelace Card Setup

Home Miner Studio includes an automated Lovelace resource synchronizer. Upon starting, it automatically registers the static resource path:
```text
/home_miner_studio/home-miner-cards.js
```
No manual file copying to `/config/www` is required!

### Adding the Card to Your Dashboard
1. Open any dashboard view and click **Edit Dashboard** (`✏️`).
2. Click **Add Card** and scroll to the bottom to select **Manual**.
3. Paste the following configuration:

```yaml
type: custom:home-miner-fleet-card
```

### Optional Card Configuration Options:
```yaml
type: custom:home-miner-fleet-card
title: "BoxerDawg Mining Command"  # Custom dashboard header title
filter_host: "192.168.1.91"         # Restrict card to a single rig IP (Single Rig Mode)
filter_type: "bitaxe"               # Restrict card to a specific hardware family
sound_mode: "geiger"                # Default acoustic mode: off | geiger | chimes
glass_mode: "dark"                  # Instrument aesthetic: dark | light | automotive
```

---

## ⚡ 3. Onboarding Your First Miner

You have two convenient ways to register miners:

### Method A: Automated Subnet Discovery (Recommended)
1. Open the Home Miner Studio dashboard card.
2. Click the **Discovery** (`🔍`) button in the top command bar.
3. The integration will scan your local LAN `/24` subnet for responsive AxeOS (Port 80) and CGMiner RPC (Port 4028) hardware.
4. Detected miners appear in a visual grid with device names, detected ASIC chips, and IP endpoints.
5. Select the miners you want to onboard and click **Import Selected**.

### Method B: Manual Configuration Flow
1. In Home Assistant, navigate to **Settings** > **Devices & Services** > **Add Integration**.
2. Search for **Home Miner Studio**.
3. Fill in the setup form:
   - **Friendly Name**: e.g. `Living Room Bitaxe Gamma`
   - **Miner Type**: Select `Bitaxe`, `NerdQaxe`, `Canaan Avalon Nano`, `NerdMiner`, `Whatsminer`, or `Antminer`.
   - **Host / IP Address**: e.g. `192.168.1.91`
   - **Port**: `80` (AxeOS / NerdMiner) or `4028` (CGMiner RPC).
   - **Coin**: Target cryptocurrency (default `BTC`).
4. Click **Submit**.

---

## 💡 4. Linking Electricity Tariff Tracking

Home Miner Studio accurately calculates gross revenue, net daily profit, and power costs by connecting directly to your utility tariff sensors:

1. When adding or editing a miner (**Edit Miner** modal or Integration Options), set the **Electricity Rate Sensor** field.
2. Select your utility pricing entity (for example: `sensor.electricity_price_per_kwh` or `sensor.amber_general_usage_price`).
3. Home Miner Studio will continuously track real-time power draw against the active tariff, displaying:
   - `$ / day` power costs in the KPI ribbon.
   - Net profit in the Multi-Coin Yield Matrix.
   - Automatic solar throttling triggers.

---

## 💾 5. Create Your First Fleet Backup

Once your miners and pools are configured, Home Miner Studio displays an `Advised` badge on the **Backup** button in the top bar.
1. Click **Backup** (`💾`) > **Download JSON Backup**.
2. Save your fleet configuration JSON safely. This preserves all friendly names, tuning configurations, pool URLs, and utility rate sensors.

---

Next: Explore the [Supported Hardware Matrix](Supported-Hardware) for rig-specific optimization guides!
