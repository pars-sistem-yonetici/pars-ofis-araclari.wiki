# Installation

Pars Ofis Araçları ships in two forms. Both are on the [latest release](https://github.com/pars-sistem-yonetici/pars-ofis-araclari/releases/latest) page.

| Package | File | When to use |
|---|---|---|
| Setup | `Pars-Ofis-Araclari-Setup-1.5.2.exe` | If you want a Start menu shortcut and an uninstall entry |
| Portable | `Pars-Ofis-Araclari-Portable-1.5.2.zip` | If you want to run it without installing or carry it on a USB drive |

## Installing with Setup

1. Run the Setup file.
2. Choose the language (Türkçe or English).
3. Read and accept the licence.
4. Confirm the install folder. The default is inside your user profile, so no administrator rights are needed.
5. Open the app right away when the installer finishes.

To remove it, use Windows Settings > Apps.

## Portable use

1. Extract the zip to any folder.
2. Run `ParsOfisAraclari.exe`.

Settings are kept in the Windows user profile (registry). Moving the portable folder to another computer does not move your settings or download history.

## Silent install

Tick **Sessiz kur** (Silent install) next to the **İndir** (Download) button in the program details pane, and the installer runs without windows once the download finishes. The choice is remembered.

- The installer type is recognised from the file: MSI, Inno Setup, NSIS, InstallShield, WiX Burn, Squirrel.
- If the type is unknown and the program has a winget id, `winget install --silent` is used.
- Windows may ask for UAC approval when the installer needs administrator rights.
- When it finishes, the app shows "Installed · Ready", a tray notification and marks the program as **Installed** in the catalog. A failed install reports its exit code.

## Language

Change the interface language in **Settings > Language**. The window is rebuilt in place without restarting the app.

## Download folder

The default download folder is Windows' `Downloads` folder. Change it in **Settings > Download folder**.

## Updating

The app checks for new versions by itself: on launch and at the interval chosen under **Settings > Updates** (every 6, 12 or 24 hours; can be turned off). Use **Check for updates** in the same section to check right away.

- **Copy installed with Setup:** after you confirm, the new Setup package is downloaded and its SHA-256 digest verified; the app closes, the installer runs silently and the app is started again.
- **Portable copy:** the portable package is downloaded from inside the app (progress, pause/resume). Extract the zip over the current folder when it finishes.

## Download settings

Under **Settings > Download settings**:

- **Concurrent downloads:** how many downloads run at once (1-6). The rest are queued.
- **Speed limit:** a shared cap for all downloads (unlimited or 512 KB/s - 10 MB/s).
- **Proxy:** `http://host:port`, `socks5://host:port` or `user:password@host:port`. Leave it empty to follow the system proxy.

The list of downloaded files lives on the **Downloads > Download history** page: redownload an entry or open its folder from there.

## Appearance

**Settings > Appearance** chooses the light/dark theme and a colour palette (Warm paper, Midnight blue, Sage).
