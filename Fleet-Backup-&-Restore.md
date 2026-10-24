# 💾 Fleet Configuration Backup & Restore Console

Configuring a fleet of cryptocurrency miners involves custom tuning frequencies, core voltages, pool observer tokens, and utility tariff sensors. Home Miner Studio includes a dedicated **Fleet Configuration Backup & Restore Console** to ensure your fleet setup can be preserved, migrated, or recovered in seconds.

---

## 🛡️ Key Backup Features

- **1-Click JSON Export**: Downloads a clean, portable `.json` backup of your entire fleet.
- **Full Metadata Preservation**: Saves miner types, friendly names, IP hosts, ports, coin selections, pool providers, wallet keys, electricity sensor links, and custom scan intervals.
- **Interactive Restore Dialog**: Drag-and-drop file upload with live schema validation and instant rig preview before committing.
- **Merge vs. Overwrite Modes**: Choose whether to add newly discovered rigs to your existing fleet or replace existing entries.
- **Admin RBAC Enforcement**: Both backup export and restore endpoints strictly require Home Assistant administrator privileges (`user.is_admin`).

---

## 📥 How to Export a Fleet Backup

1. In the Home Miner Studio dashboard, click the **Backup** (`💾`) button in the top command bar.
2. The Backup modal displays your current fleet size and your **Last Backup** timestamp.
3. Click **Download JSON Backup** (`💾 Download Fleet Backup (JSON)`).
4. Your browser will prompt you to save `home-miner-studio-fleet-backup-<date>.json`.
5. Once downloaded, the `Advised` badge clears, and the modal records your new backup timestamp in browser local storage.

---

## 📤 How to Restore a Fleet Backup

1. Open the **Backup** modal (`💾`) and switch to the **Restore Fleet Configuration** tab.
2. Drag and drop your `.json` backup file into the drop zone, or click **Choose File**.
3. Home Miner Studio validates the JSON structure and displays a preview:
   - Number of miners found in the backup file.
   - List of hardware types, hostnames, and IP addresses.
4. Select your **Restore Mode**:
   - **Merge & Update (Recommended)**: Adds any new miners found in the file and updates existing miners matching the same host IP.
   - **Clean Overwrite**: Removes existing miners and recreates only the miners defined in the backup file.
5. Click **Execute Restore**. Home Assistant will reload your entries and immediately begin polling your rigs.

---

## 📄 JSON Backup Schema Specification

The generated backup file adheres to the following JSON structure:

```json
{
  "version": 1,
  "exported_at": "2026-10-24T15:30:00Z",
  "fleet_count": 2,
  "miners": [
    {
      "name": "Living Room Bitaxe Gamma",
      "miner_type": "bitaxe",
      "host": "192.168.1.91",
      "port": 80,
      "coin": "BTC",
      "pool_provider": "helios",
      "pool_wallet": "bc1qyourwalletaddress",
      "pool_token": "",
      "electricity_rate_sensor": "sensor.electricity_tariff_kwh",
      "scan_interval": 30
    },
    {
      "name": "Office Avalon Nano 3S",
      "miner_type": "cgminer_rpc",
      "host": "192.168.1.95",
      "port": 4028,
      "coin": "BTC",
      "pool_provider": "public_pool",
      "pool_wallet": "bc1qyourwalletaddress",
      "pool_token": "",
      "electricity_rate_sensor": "sensor.electricity_tariff_kwh",
      "scan_interval": 30
    }
  ]
}
```

---

## 🔌 Programmatic REST API Endpoints

You can automate backup archiving via scripts or curl using Home Assistant's Long-Lived Access Tokens:

### 1. Export Fleet Backup
```http
GET /api/home_miner_studio/backup
Authorization: Bearer <YOUR_HA_LONG_LIVED_TOKEN>
```
*Returns*: `200 OK` with JSON configuration and `Content-Disposition: attachment; filename="home-miner-studio-fleet-backup-....json"`.

### 2. Restore Fleet Backup
```http
POST /api/home_miner_studio/restore
Authorization: Bearer <YOUR_HA_LONG_LIVED_TOKEN>
Content-Type: application/json

{
  "overwrite": false,
  "miners": [ ... ]
}
```
*Returns*: `200 OK` with summary: `{"success": true, "imported": 2, "updated": 0, "errors": []}`.
