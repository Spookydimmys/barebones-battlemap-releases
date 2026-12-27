<p align="center">
  <img src="assets/icon.png" alt="Barebones Battlemap" width="84" />
</p>

<h1 align="center">Barebones Battlemap (Alpha )</h1>

<p align="center">
  <strong>A lightweight, locally hosted virtual tabletop with only the essentials.</strong><br />
  Run it on your machine for at-home tabletop sessions — players join on mobile, tablet, or PC by scanning a QR code.
</p>

<p align="center">
  <a href="https://github.com/Spookydimmys/barebones-battlemap-releases/releases/latest"><strong>Download Latest Release</strong></a>
  &nbsp;·&nbsp;
  <a href="#getting-started">Getting Started</a>
  &nbsp;·&nbsp;
  <a href="#system-requirements">System Requirements</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Spookydimmys/barebones-battlemap-releases/issues">Report an Issue</a>
</p>

---

## What Is Barebones Battlemap?

**Barebones Battlemap** is a lightweight virtual tabletop (VTT) that runs directly on the DM's computer and hosts sessions over your **local network (Wi-Fi / LAN)** — built specifically for in-person, at-home tabletop RPG sessions.

No accounts, no subscriptions, no cloud uploads, and no heavy rule-system setup. Just drop in a map, place your tokens, and play. Players don't need to install anything: they scan a **QR code** from their **phone, tablet, or laptop** and join straight from their browser.

---

## What's Included

### For the DM (Desktop App)
- **Campaigns, Maps & Archive** — Organize encounters into campaigns and folders, switch maps from the top ribbon, and prep on one map while players stay on their live view.
- **Layers & Hidden Prep** — Stack map images, toggle visibility, and keep hidden creatures on the **DM Token Layer** until you're ready to reveal them.
- **Tokens, Auras & Conditions** — Drag-and-drop token library, grid snapping, inline HP and elevation quick-steppers, auras, condition markers, and per-field DM/Player visibility toggles.
- **Drawing, Ruler & Pings** — Freehand and shape drawing, 5e-style distance & AoE measurement (with optional player broadcast and pinning), live movement rulers when dragging tokens, and map pings.
- **Local Auto-Save** — Saves automatically every 30 seconds and on major edits. Everything stays on your machine.

### For Players (Mobile, Tablet & PC Browser)
- **Instant QR Code Join** — Scan the DM's QR code (or enter the local network URL), pick your character from the party roster, or join as a spectator.
- **Touch & Mouse Ready** — Independent pan and zoom (including two-finger pinch-zoom on phones and tablets).
- **Interactive Tabletop Tools** — Move tokens the DM grants you control over, adjust your token's HP/elevation, measure distances, draw annotations, and ping the map.

---

## Getting Started

1. **Download the app**  
   Grab the latest Windows portable build (`Barebones-Battlemap-*-portable.exe`) from the **[Releases](https://github.com/Spookydimmys/barebones-battlemap-releases/releases/latest)** page — no installation required, just double-click to run.

   > [!NOTE]
   > **First-launch prompts (Alpha build):**
   > - **Windows SmartScreen:** Because early alpha builds aren't code-signed yet, Windows may show *"Windows protected your PC."* Click **More info → Run anyway** to launch.
   > - **Windows Firewall:** When prompted, make sure **Private networks** is checked and click **Allow** so players on your Wi-Fi can connect to your table.

2. **Set up your session**  
   Create a campaign, drag a map image and tokens onto the canvas, and add your party members in **Player Roster** (top bar).

3. **Connect players via QR code**  
   Click **Network / LAN** in the top bar. Have players scan the **QR code** with their phone or tablet camera — or open the displayed `http://<your-ip>:30000` link on a laptop/PC — while connected to the same Wi-Fi network.

4. **Start playing**  
   Players select their character on the login screen and immediately see the live battlemap. To let a player move a token, select the token and assign them under **Controlled By** in the Properties panel.

---

## System Requirements

### DM (Host Machine)
| Requirement | Minimum | Recommended |
|---|---|---|
| **Operating System** | Windows 10 (64-bit / x64) | Windows 10 or Windows 11 (64-bit) |
| **Graphics** | WebGL 2–capable GPU with current drivers | Dedicated or modern integrated GPU |
| **Memory (RAM)** | 4 GB | 8 GB+ (especially for large high-res maps) |
| **Storage** | 200 MB free space | 1 GB+ for map backgrounds & token libraries |

> Currently available as a **Windows x64** portable executable.

### Players (Browser Clients)
| Requirement | Details |
|---|---|
| **Devices** | Any smartphone, tablet, laptop, or desktop PC |
| **Browser** | Modern browser with **WebGL 2** support — Chrome, Edge, Firefox, Safari (iOS / iPadOS / macOS), or Android Chrome |
| **Install Required** | None — runs entirely in the browser |

### Network
- **Same local network:** The DM machine and all player devices must be connected to the same Wi-Fi / LAN. **No internet connection is required during play.**
- **Default port:** TCP `30000` (configurable inside **Network / LAN**; restart the app after changing ports).
- **Troubleshooting tip:** If players can't load the page, check that your Wi-Fi isn't using "Client / AP Isolation" (common on guest Wi-Fi networks) and that Windows Firewall allows Barebones Battlemap on your Private network.

---

## Quick Reference

### Keyboard Shortcuts (DM)
| Shortcut | Action |
|---|---|
| `V` / `H` / `D` / `R` | Switch tools: Select / Pan / Draw / Ruler |
| `Space` + Drag | Pan canvas |
| Scroll Wheel | Zoom toward cursor |
| `Ctrl+C` / `Ctrl+V` | Copy / paste selected tokens |
| `Alt+Drag` | Duplicate selected token |
| `Delete` / `Backspace` | Delete selected items |
| `Ctrl+S` | Save now |
| `Ctrl+N` | Create a new map in the current campaign |

### Save Data & Upgrading
Campaigns, maps, token libraries, themes, and settings are stored separately from the portable `.exe` at:

```text
%APPDATA%\Barebones Battlemap
```

When a new build comes out, you can replace the `.exe` without losing any of your campaigns or tokens.

<details>
<summary><strong>Upgrading from the TinyVTT Playtest?</strong></summary>

Because this release rebrands the app to **Barebones Battlemap**, its Windows data folder moved from `%APPDATA%\TinyVTT` to `%APPDATA%\Barebones Battlemap` (clean break — no automatic migration).

To bring over existing campaigns or library tokens once:
1. Open `%APPDATA%\TinyVTT` in File Explorer.
2. Copy **only** your app data (`campaigns/`, `archive/`, `library/`, and `config.json` — skip `Cache/`, `GPUCache/`, `Local State`, and legacy `theme.json`/`icons.json`) into `%APPDATA%\Barebones Battlemap`.

</details>

---

## Alpha Testing & Feedback

Barebones Battlemap is currently in **early public alpha (`v0.1.0-alpha.1`)**. Thanks for helping test it!

If you run into a bug, hit a weird mobile layout issue, or have a suggestion for an essential feature, please open an issue on the **[Issues](https://github.com/Spookydimmys/barebones-battlemap-releases/issues)** page (or send feedback directly). Letting us know what device/browser you were using and what you were doing when it happened helps a ton.
