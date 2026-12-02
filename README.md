# Barebones Battlemap

Self-hosted virtual tabletop for local-network tabletop RPG play. *(Formerly TinyVTT.)*

## Download

Grab the latest Windows portable app from the **[Releases](https://github.com/Spookydimmys/barebones-battlemap-releases/releases/latest)** page — no installation required.

## Quick Setup (Windows)

1. Download **`Barebones-Battlemap-0.1.0-alpha.1-portable.exe`** from the latest release and double-click it to run.
2. **If Windows shows "Windows protected your PC":** click **More info**, then click **Run anyway**. *(This appears because early alpha builds aren't code-signed yet.)*
3. **If Windows Firewall pops up:** make sure **Private networks** is checked and click **Allow** so players on your Wi-Fi can connect to your table.

Your campaigns, maps, token library, theme, and settings are saved automatically in your Windows user folder (`%APPDATA%\Barebones Battlemap`), so you can replace the `.exe` with newer builds without losing your data.

## Upgrading from TinyVTT Playtest?

Because this release rebrands the app to **Barebones Battlemap**, its Windows data folder moved from `%APPDATA%\TinyVTT` to `%APPDATA%\Barebones Battlemap` (clean break — no automatic migration).

To bring over existing campaigns or library tokens once:
1. Open `%APPDATA%\TinyVTT` in File Explorer.
2. Copy **only** your app data (`campaigns/`, `archive/`, `library/`, and `config.json` — skip `Cache/`, `GPUCache/`, `Local State`, and legacy `theme.json`/`icons.json`) into `%APPDATA%\Barebones Battlemap`.
