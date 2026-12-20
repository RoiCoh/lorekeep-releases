<p align="center"><img src=".github/lorekeep-icon.png" width="128" height="128" alt="Lorekeep"></p>

<h1 align="center">Lorekeep</h1>

Lorekeep is a desktop app for running tabletop RPG campaigns (D&D 5e): your campaign's pages, maps, encounters, initiative and
the rules reference in one window, in English or Hebrew. This page holds the Windows installers only: no source code.

## Install (Windows)

1. Open **[the latest release](https://github.com/RoiCoh/lorekeep-releases/releases/latest)** and download
   `Lorekeep-Setup-<version>.exe` (under **Assets**).
2. Run it. Lorekeep installs for you alone (no admin rights) and opens.
3. Windows may say **"Windows protected your PC"**, because the installer isn't signed. Click **More info**, then **Run anyway**.

## Updates

Lorekeep updates itself from this page: it checks when it starts and every few hours, downloads a new version in the background,
and asks you to restart. Your data is backed up before every update. Settings › This computer › Updates shows where it stands and
has **Check now**.

## No-install version

`Lorekeep-Portable-<version>.exe` runs from any folder or USB drive and keeps its data in a **Lorekeep Data** folder beside it.
It doesn't update itself: it says when a new version is out, and you put the new file in place of the old one.

## Your data

- Kept on your computer only, in `%APPDATA%\Lorekeep\data`. Settings › This computer can move it.
- Automatic backups: once a day and before every update (Settings › This computer › Automatic backups).
- Uninstalling Lorekeep keeps your data.

## Players

Your players don't need this app: the player app runs on their phones at
**[roicoh.github.io/lorekeep-player](https://roicoh.github.io/lorekeep-player/)** (add it to the home screen to install it).

To send updates straight to your players' phones, Lorekeep needs your own free Firebase project (from version 145 there is no
shared one). Set it up once, in about 15 minutes, with **[the guide](docs/firebase/README.md)**, then paste it in
Settings › This computer › Players' phones. Without it everything else works, and updates go to players as files or chat messages.

## Files on each release

| File | What it is |
| --- | --- |
| `Lorekeep-Setup-<version>.exe` | The installer: download this one |
| `Lorekeep-Portable-<version>.exe` | The no-install version |
| `latest.yml`, `*.blockmap` | Used by the app's own updates: no need to download them |

Lorekeep is an unofficial fan tool, not affiliated with or endorsed by Wizards of the Coast.
