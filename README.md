# UwUclient 🌸

<p align="center">
  <b>A Pink Kawaii & Glassmorphism Fabric Utility Client for Minecraft 1.21.11</b><br/>
  <sub>Base Finding • Crystal & Anchor PvP • DonutSMP Suite • Custom Skies, Capes & 3D Models • 180+ Modules</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Minecraft-1.21.11-ff7ec3?style=flat-square" alt="Minecraft 1.21.11" />
  <img src="https://img.shields.io/badge/Loader-Fabric%200.19.2%2B-c77dff?style=flat-square" alt="Fabric" />
  <img src="https://img.shields.io/badge/Java-21%2B-f472b6?style=flat-square" alt="Java 21" />
  <img src="https://img.shields.io/badge/Version-1.0.0-10b981?style=flat-square" alt="Version 1.0.0" />
</p>

---

## ✨ Highlights

- **Glassmorphism ClickGUI & Themes**
  - Smooth glass panels with `Ctrl+F` search, middle-click keybinding, and `Ctrl + Scroll` UI scaling.
  - Built-in theme engine (`UwU Sakura`, `Midnight Purple`, `Ocean Blue`, `Neon Mint`, `Rainbow`, `Galaxy`), customizable HUD layout editor, `TargetHUD`, `InventoryHud`, `RegionMap`, and `SpotifyPlayer`.
- **Base Finding & World Scanners**
  - `ChunkRouteOptimizer` (autonomous underground route planner & minimap), `StorageESP`, `SpawnerBeam`, `BaseESP`, `ChunkFinder`, `LightFinder`, `NetheriteFinder`, `TunnelHoleESP`, `BedrockVoidESP`, `MotionScanner`, `Waypoints`, and `LitematicaPrinter`.
- **Combat & Crystal / Anchor PvP**
  - `KillAura`, `TriggerBot`, `AutoCrystal`, `AutoDTap`, `SafeAnchor`, `AnchorPearl`, `DoubleAnchor`, `AnchorMacro`, `MaceSwap`, `AutoTotem`, `AutoInvTotem`, `ShieldBreaker`, `QuickWindCharge`, `Criticals`, `Velocity`, `Backtrack` / `Reach` helpers.
- **DonutSMP & Survival Automation**
  - `OrderDropper`, `AutoSell`, `AutoSpawnerSell`, `AuctionSniper`, `StaffLive`, `AutoLog` (health, min totems, staff proximity, panic command), `ChatAlerts`, `DeathPopCoords`, `LagNotifier`, `FakePay`, `FakeRank`.
- **Kawaii Visuals & Cosmetics**
  - `Capes` (animated UwU & official Minecraft capes), `CustomModels`, `CustomAccessories` (`ChinaHat`, `KawaiiPet`), `CustomSky`, `AtmosphericParticles`, `KawaiiFX`, `Trails`, `JumpCircles`, `HitBubbles`, `MotionBlur`, `ViewModel`, `SwingAnimations`.
- **Reliable Config & Update System**
  - Debounced auto-save, atomic file writes, shutdown hook, rolling backups, named profiles (`.config save/load`), and built-in version/update checking.

---

## 📦 Installation

1. Install **Fabric Loader** for Minecraft **1.21.11** and **Fabric API**.
2. Download the latest `.jar` from the **[Releases](../../releases)** page.
3. Drop the `.jar` into your `.minecraft/mods` folder (works with **Prism Launcher**, **Modrinth App**, and the **Official Launcher**).
4. Launch the game and complete the quick 24h key verification when prompted.

---

## ⌨️ Default Keybinds & Commands

| Shortcut | Action |
|---|---|
| `Right Shift` | Open ClickGUI (rebindable in Minecraft Controls) |
| `Ctrl + F` (in GUI) | Search modules |
| `Middle Click` (in GUI) | Bind key to module |
| `Ctrl + Mouse Wheel` (in GUI) | Scale ClickGUI |

### Chat Commands
- `.config save <name>` / `.config load <name>` / `.config delete <name>` / `.config list` — manage profiles (`config/uwu/profiles`)
- `.name <name>` / `.name reset` — client-side `NameChanger`
- `.serverinfo` / `.serverinfo copy` — inspect or copy current server info

---

## ⚙️ Config Files
All configuration files are stored inside `.minecraft/config/`:
- `uwuclient.json` — module states & settings
- `uwuclient-hud-layout.json` — HUD widget positions & scales
- `uwuclient-dropdown.json` — ClickGUI panel positions
- `config/uwu/` — automatic backups & named profiles

---

## 🛠️ Building from Source

```bash
# Development build
./gradlew clean build

# Run client in dev environment
./gradlew runClient

# Full release build (Gradle + ProGuard + Skidfuscator)
powershell -ExecutionPolicy Bypass -File .\build-release.ps1
```

Release artifacts are output to `build/libs/`.

---

## 📄 License
See `src/main/resources/NOTICE.md` for third-party notices and credits.
