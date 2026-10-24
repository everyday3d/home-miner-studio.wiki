# 🎯 Solo Block Lottery Radar & Acoustic Telemetry

One of the flagship innovations in Home Miner Studio is the **Solo Block Lottery Radar** — an interactive audiovisual module that turns solo Bitcoin lottery hashing into an engaging, tangible experience.

---

## 🧮 1. Mathematical Solo Block Odds Engine

Solo mining is fundamentally a probabilistic search for a hash value that falls below the global Bitcoin network target. 

Home Miner Studio continuously queries the live Bitcoin network difficulty (and spot block height) and computes your fleet's exact statistical odds in real time:

$$\text{Expected Seconds per Block} = \frac{\text{Network Difficulty} \times 2^{32}}{\text{Fleet Hashrate (H/s)}}$$

### Example Odds for Common Setups:
- **Bitaxe Gamma (~1.7 TH/s)**:
  - Daily Block Probability: `~0.00000004%`
  - Expected Block Reward: `3.125 BTC` (~$210,000 USD) + Transaction Fees.
- **Avalon Nano 3S (~5.0 TH/s)**:
  - Daily Block Probability: `~0.00000012%`
- **Quad NerdQaxe (~4.8 TH/s)**:
  - Daily Block Probability: `~0.00000011%`

---

## 📡 2. 360° Sweeping Lottery Radar Stage

The dashboard features an animated 360° sweeping phosphorescent green and cyan radar screen:

- **Sweeping Beam**: High-framerate polar sweep searching the hash space.
- **Target Distance Blips**: Displays dynamic blips representing your highest difficulty shares submitted during the active session.
- **Difficulty Concentric Rings**:
  - `Ring 1 (Center)`: `100K Diff`
  - `Ring 2`: `1M Diff (Mega Share)`
  - `Ring 3`: `10M Diff`
  - `Ring 4`: `100M Diff (Super Share)`
  - `Ring 5 (Outer Edge)`: `Global Network Block Target (~100 Trillion Diff)`
- **Golden Milestone Orbit**: Whenever your miner hits a difficulty share exceeding `1,000,000`, a bright pulsing amber blip enters the radar orbit with radiating shockwave rings.

---

## 🔊 3. Synthesized Acoustic Telemetry (Web Audio API)

Mining nonces in silence makes it hard to appreciate the billions of computations executing every second. Home Miner Studio features a zero-dependency synthesized audio engine built with the HTML5 Web Audio API:

### Selectable Audio Modes:
Click the **Sound** button (`🔊`) in the top command bar to cycle through:

1. 🔇 **Audio: OFF**: Complete silence for quiet environments.
2. 📻 **Geiger: ON (Tactile Mechanical Clicks)**:
   - Emulates a laboratory Geiger-Müller radiation counter.
   - Dual-oscillator bandpass filter (centered at `1900 Hz`) generating sharp tactile mechanical snaps whenever nonces and shares stream in.
3. 🔔 **Chimes: ON (High-Harmonic Crystal Bells)**:
   - Synthesizes crystal bell chords using pure triangle wave harmonics (`E6` 1318 Hz, `B6` 1975 Hz, `E7` 2637 Hz).
   - Rings melodic chords whenever higher-difficulty shares hit your pool.

> [!NOTE]
> All audio is synthesized purely in the browser using mathematical oscillator frequencies — zero external MP3s or audio files are downloaded.

---

## 🏆 4. Victory Confetti Fanfare Celebration

When your miner solves a valid Bitcoin block (`found_blocks` incremented or simulated via the `Solo Block Test` button):

1. **Victory Arpeggio**: Plays a triumphant 4-note ascending crystal arpeggio:
   - `C5 (523.25 Hz)`
   - `E5 (659.25 Hz)`
   - `G5 (783.99 Hz)`
   - `C6 (1046.50 Hz)`
2. **Particle Confetti Cannon**: An HTML5 canvas explosion launches hundreds of celebratory multi-colored particles across your dashboard.
3. **Banner Announcement**: The top header glows emerald green announcing your block subsidy payout!
