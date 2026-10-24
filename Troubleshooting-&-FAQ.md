# 🔧 Troubleshooting & Frequently Asked Questions

This guide addresses common questions, networking scenarios, and troubleshooting steps for Home Miner Studio.

---

## 🔍 1. Subnet Discovery Troubleshooting

### Issue: "Discovery does not find my miners on the LAN"
1. **Isolated Subnets / VLANs**:
   - The automated discovery scanner sweeps the `/24` subnet where Home Assistant resides (e.g. `192.168.1.0/24`).
   - If your miners are placed on an isolated IoT or Guest VLAN (e.g. `192.168.20.0/24`), discovery will not probe across subnets unless configured in existing entries.
   - **Resolution**: Use the **Add Miner** (`➕`) button in the command bar to add the miner's IP manually. Once one miner on that subnet is registered, future discovery scans will automatically scan both subnets.
2. **Port Mismatch**:
   - AxeOS (Bitaxe, NerdQaxe) and NerdMiner listen on **Port 80**.
   - CGMiner hardware (Avalon Nano, Whatsminer, Antminer) listens on **Port 4028**.
   - Verify that your hardware is not running an alternative custom port.

---

## 🔌 2. Connectivity & Home Assistant Repairs Integration

Starting in `v0.7.9`, Home Miner Studio integrates with Home Assistant's native **Issue Registry & Repairs Dashboard**:

### What Happens When a Miner Disconnects:
- If a miner fails to respond during a polling cycle (e.g. Wi-Fi drop or power cycle), Home Assistant registers an issue under **Settings** > **System** > **Repairs**:
  ```text
  ⚠️ Miner Unreachable (192.168.1.91)
  ```
- If an AxeOS miner rejects authentication, an error issue is created:
  ```text
  🚨 Miner Authentication Failed (192.168.1.91)
  ```
- **Self-Healing Resolution**: As soon as the miner powers back on and establishes network communication, Home Miner Studio **automatically clears and deletes the repair issue** without manual user intervention.

---

## 🔄 3. Browser Cache-Busting (Lovelace Card)

Web browsers aggressively cache Lovelace card JavaScript files (`max-age=2678400`). If you just updated the integration but your dashboard still shows an older version:

1. **Purge Browser Cache via Dashboard Card**:
   - Hold **Shift** and click the **Refresh** (`🔄`) button in the top command bar, OR
   - Click the cyan version pill in the top header (`v0.7.10`).
   - This force-purges the browser cache and forces an immediate reload.
2. **Trigger Cache-Busting Service**:
   - In Home Assistant, open **Developer Tools** > **Services**.
   - Call service `home_miner_studio.bust_card_cache`.
   - This increments the in-memory Lovelace resource timestamp registry via WebSocket.

---

## 🔑 4. Pool Credentials & Authentication Errors

### Mining-Dutch: "Mining-Dutch rejected the API key"
- **Cause**: Entering a worker username (e.g. `jbuch.miner1`) into the **Pool API Token** field.
- **Resolution**: Mining-Dutch requires your **64-character hexadecimal API Key** (found under *Edit Account* on the Mining-Dutch web dashboard). Paste the 64-hex key into the **Pool API Token** field, and enter your worker name into the **Pool Wallet** field.

### ViaBTC: "401 Unauthorized"
- **Cause**: Using account password instead of observer token.
- **Resolution**: Generate a read-only **Observer Link** in ViaBTC settings and paste the token key into the **Pool Wallet / Token** field.

---

## ❓ Frequently Asked Questions (FAQ)

### Q: Does Home Miner Studio charge a developer fee or divert hashrate?
> **A: NO.** Home Miner Studio has **0% developer fee**. 100% of your hashrate, valid nonces, and block rewards belong exclusively to you. The software is 100% free and open-source under the MIT license.

### Q: Can I run multiple dashboard cards for different rooms?
> **A: YES.** You can add as many cards as you like across your Lovelace dashboards. Use the `filter_host` or `filter_type` options in YAML:
> ```yaml
> type: custom:home-miner-fleet-card
> filter_type: "bitaxe"
> title: "Living Room Desk Minis"
> ```

### Q: Does Home Miner Studio require an active Internet connection?
> **A: NO.** For local hardware monitoring and controls, all communication happens 100% over your local LAN. An Internet connection is only utilized to query public pool stats (if you enable pool tracking) and CoinGecko/Kraken spot prices.

### Q: Can I control my miner when away from home?
> **A: YES.** If you have Home Assistant Cloud (Nabu Casa), a VPN (WireGuard / Tailscale), or a secure reverse proxy, you can monitor hashrates, receive overheat alerts, and tune frequencies securely from your smartphone anywhere in the world.
