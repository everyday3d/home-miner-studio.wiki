# 🔬 Live Stratum Particle Pipeline (Visual Block Assembly)

The **Live Stratum Particle Pipeline** is an animated visualizer that illustrates how your hardware receives work from a mining pool, iterates nonces, verifies Merkle roots, and packages candidate Bitcoin blocks.

---

## 🎨 1. Real-Time Canvas Particle Stream

At the heart of the pipeline is a high-framerate HTML5 Canvas animation:

- **Ingress Pipe**: Color-coded particles represent raw stratum jobs streaming from your pool's socket connection into your ASIC dies.
- **Hashing Core Chamber**: Particles accelerate and converge into an animated Merkle root tree, showing candidate nonces being evaluated against the target difficulty.
- **Egress / Golden Nonce Pipe**: Shares that meet your pool's share difficulty stream toward the pool gateway.
- **Golden Nonces**: Whenever a share satisfies the high difficulty threshold, an illuminated golden particle with trailing sparklers shoots across the chamber.

---

## 📊 2. Live Block Header Telemetry

The pipeline card provides a live cryptographic breakdown of the candidate block currently being mined by your fleet:

| Stratum Metric | Cryptographic Purpose | Live Display |
|:---|:---|:---|
| **Stratum Ingress** | Active Stratum endpoint and TCP connection state | `stratum.heliospool.com:3333` (`Alive ●`) |
| **Block Height** | Current global blockchain height | `Block #867,420` |
| **Job ID** | Unique mining job seed dispatched by the pool | `Job #a7f39c` |
| **Merkle Root** | 256-bit hash aggregating all candidate block transactions | Verified cryptographic hash |
| **Target Bits / Diff** | Compact representation of the target difficulty | `0x17034219` |
| **Golden Ticker** | Live rotating hex nonces meeting session criteria | `0x00000000A8F1...` |

---

## 🎛️ 3. Pipeline Controls & Multi-Coin Switching

### Compact Expand / Collapse Mode:
By default, the pipeline rests in a slim, single-line status bar above your workstation cards so it doesn't crowd small mobile screens. 
- Click **Inspect** (`▼`) to expand the full particle visualizer and block assembly telemetry.
- Click **Hide** (`▲`) to collapse it back to the slim ribbon.

### Nonce Stream Pause Toggle:
On lower-powered wall tablets or smartphones, you can click **Pause** (`⏸`) to halt the 60 FPS canvas loop, saving CPU cycles and tablet battery while keeping telemetry data live.

### Multi-Coin Target Selector:
The header features an instant coin selector grouping supported SHA-256 cryptocurrencies across pool providers:
- **Bitcoin** (`BTC`) — Helios Pool / Public-Pool
- **Bitcoin Cash** (`BCH`) — Mining-Dutch / 2Miners
- **DigiByte** (`DGB`) — SHA-256 Mining-Dutch
- **Wojak Coin** (`WOJAK` / `WJK`) — High-yield SHA-256 meme coin
- **Bellcoin** (`BELLS`) — Scrypt / SHA-256 hybrid
- **Pepe** (`PEPE`) — SHA-256 micro-cap
