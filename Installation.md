# Installation

Pars Ofis Araçları ships in two forms. Both are on the [latest release](https://github.com/pars-sistem-yonetici/pars-ofis-araclari/releases/latest) page.

| Package | File | When to use |
|---|---|---|
| Setup | `Pars-Ofis-Araclari-Setup-1.3.1.exe` | If you want a Start menu shortcut and an uninstall entry |
| Portable | `Pars-Ofis-Araclari-Portable-1.3.1.zip` | If you want to run it without installing or carry it on a USB drive |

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
