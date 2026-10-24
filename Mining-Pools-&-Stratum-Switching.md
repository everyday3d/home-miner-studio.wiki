# 🌐 Mining Pools & 1-Click Stratum Switcher

Home Miner Studio features native support for 7 leading cryptocurrency mining pool architectures, providing real-time pool-side hashrates, unpaid wallet balances, estimated revenues, and instant 1-click stratum endpoint switching.

---

## 🏊 Supported Pool Providers

| Provider | Supported Coins | Payout Architecture | Authentication Credential | Telemetry Metrics Provided |
|:---|:---|:---|:---|:---|
| **Helios Pool** (`helios`) | BTC, BCH | Solo CKPool | Bitcoin Wallet Address | Worker Hashrate (1m/5m), Active Workers, Session & Lifetime Best Share (`pool_best_share`), Block Bounty |
| **Mining-Dutch** (`mining_dutch`) | Multi-Algo SHA-256 Auto-Exchange | PPLNS / Solo | 64-character MPOS API Key | Unpaid Balance (Confirmed & Unconfirmed), 24h Estimated Revenue, Individual Worker Status, Active Worker Hashrate |
| **Public-Pool** (`public_pool`) | BTC | Open-Source Solo | Bitcoin Wallet Address | Real-Time Pool Hashrate, Active Worker Count, Best Share Difficulty |
| **2Miners** (`2miners`) | BTC, BCH, ETC, RVN | PPLNS & SOLO | Wallet Address | 24h Reward Estimate, Unpaid Account Balance, Worker Status, Pool-Side Hashrate |
| **Braiins Pool** (`braiins`) | BTC | Slush Scoring Pool | SlushPool / Braiins API Token | Unconfirmed Balance, Estimated 24h Revenue, Worker Connectivity, Scoring Hashrate |
| **ViaBTC** (`viabtc`) | BTC, BCH, LTC, KAS | PPS+ / PPLNS / SOLO | Read-Only Observer Token | Total Profit, 24h Revenue, Active Workers, Real-Time Hashrate |
| **F2Pool** (`f2pool`) | BTC, BCH, LTC, ETC | PPS+ / PPLNS | Account Name + API Secret | Daily Revenue Value (`value_today`), Unpaid Balance, Worker Hashrate |

---

## 🔑 Pool Credential Configuration

You can configure or change your pool credentials at any time in the **Edit Miner** modal or via Home Assistant Integration Options:

### Helios Pool & Public-Pool Setup
- **Pool Provider**: Select `Helios Pool` or `Public-Pool`.
- **Pool Wallet**: Paste your standard Bitcoin payout address (e.g. `bc1q...` or `1...`).
- **Pool Token**: Leave empty.

### Mining-Dutch Setup
- **Pool Provider**: Select `Mining-Dutch`.
- **Pool Wallet**: Enter your worker name (e.g. `user.worker1`).
- **Pool Token**: Paste your **64-character hexadecimal MPOS API Key** (found under *Edit Account* on the Mining-Dutch website). 

### ViaBTC Observer Token Setup
- **Pool Provider**: Select `ViaBTC`.
- **Pool Token / Wallet**: Paste your **Observer Link Token** (found under *Settings* > *Observer Links* on ViaBTC). This provides 100% read-only access without exposing your account password.

---

## ⚡ 1-Click Stratum Pool Switcher

Switching pools on mining hardware traditionally requires opening each miner's web GUI, logging in, entering stratum URLs and ports, and rebooting.

Home Miner Studio streamlines this into an instant **1-Click Stratum Switcher**:

1. In the dashboard card, switch to the **Yield** tab or click **Stratum Switcher** (`⚡`).
2. Select your desired target coin and pool preset (e.g. *Mining-Dutch Wojak*, *Helios Bitcoin Solo*, *Public-Pool BTC*).
3. Home Miner Studio dispatches the stratum configuration directly to the hardware:
   - **AxeOS (Bitaxe / NerdQaxe)**: Dispatched via `PATCH http://<ip>/api/system` with `stratumURL`, `stratumPort`, and `stratumUser`.
   - **CGMiner (Avalon / Antminer / Whatsminer)**: Dispatched over TCP socket RPC via `{"command": "addpool"}`.
4. The hardware connects to the new pool instantly without dropping power or rebooting!

---

## 🤖 Automations: Stratum Failover & Profit Switching

You can switch pools and coins automatically using the `home_miner_studio.switch_stratum` service:

```yaml
alias: "Crypto Miner — Automated Failover to Helios Pool"
description: "Switch to backup solo pool if primary pool goes offline"
trigger:
  - platform: state
    entity_id: binary_sensor.living_room_bitaxe_pool_status
    to: "off"
    for:
      minutes: 5
action:
  - service: home_miner_studio.switch_stratum
    data:
      host: "192.168.1.91"
      stratum_url: "stratum.heliospool.com"
      stratum_port: 3333
      stratum_user: "bc1qyourwalletaddress.fallback"
      stratum_password: "x"
      coin: "BTC"
  - service: notify.mobile_app_phone
    data:
      title: "🔄 Miner Failover Initiated"
      message: "Primary stratum dropped. Bitaxe rerouted to Helios Pool."
```
