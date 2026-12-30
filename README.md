<p align="center">
  <img src="docs/icon.png" width="112" alt="FielDex icon">
</p>

<h1 align="center">FielDex</h1>

<p align="center">
  <b>A second screen for PokeMMO.</b><br>
  Scan the Pokémon you're facing and see what hits it hard. Plan your team, find your way with the Town Maps and gym
  badges, and hear each Pokédex entry read aloud.<br>
  Built for the Retroid Pocket Duo's bottom screen, and it runs next to PokeMMO on Windows, Mac and Linux too.
</p>

<p align="center">
  <a href="https://fieldex.app"><b>fieldex.app</b></a> ·
  <a href="../../releases/latest"><b>Download</b></a> ·
  <a href="../../issues"><b>Report a problem</b></a>
</p>

<p align="center">
  <img src="docs/screenshots/matchups.png" width="720" alt="FielDex's Matchups tab: a Pokémon's types, what hits it hard, its stats and how the team lines up against it">
</p>

FielDex is free, with no ads, no accounts and no internet needed. It's an unofficial fan tool: see the
[notice](#notice) below.

## Download

From the [latest release](../../releases/latest):

| System | File | Notes |
| --- | --- | --- |
| **Android** 7.0+ | `FielDex.apk` | Built for the Retroid Pocket Duo. Scan needs a dual-screen handheld; everything else works on any Android device. |
| **Windows** 10/11, 64-bit | `FielDex-<version>-Setup.exe` | Installs for your Windows user, no admin rights needed. |
| | `FielDex-<version>-Windows-portable.zip` | One folder to unzip anywhere. Settings stay in its *FielDex data* folder. |
| **Mac**, macOS 13+ (testing) | `FielDex-<version>-Mac.dmg` | Apple chip or Intel. |
| **Linux**, 64-bit (testing) | `FielDex-<version>-Linux-x64.AppImage` | One file to run. |
| | `FielDex-<version>-Linux-x64.tar.gz` | The same, as a folder. |

Each release lists the files' SHA-256 checksums.

## Installing

**Android.** Copy `FielDex.apk` to the handheld and open it. Android asks once to allow installs from that app
(Files, Chrome…). On the Duo, open FielDex on the bottom screen and PokeMMO on the top one. Or, from a PC with adb:

```
adb install -r FielDex.apk
adb shell am start --display 2 -n app.pokemmohelper/.MainActivity
```

(`--display 2` is the Duo's bottom screen; leave it out on other devices.) Updates install over the old version and
keep your data.

**Windows.** The first time, Windows may say *"Windows protected your PC"*, because FielDex isn't code-signed yet.
Choose **More info → Run anyway**.

**Mac.** Open the DMG and drag FielDex into Applications. The first time, macOS says it *could not verify* FielDex,
because this test build isn't signed with an Apple Developer ID yet: choose **Done**, then **System Settings →
Privacy & Security → Open Anyway**. Scan needs macOS's Screen Recording permission (macOS asks the first time; it's
under **Privacy & Security → Screen & System Audio Recording**).

**Linux.** Make the AppImage runnable (`chmod +x FielDex-*.AppImage`, or in its Properties) and open it. If it
doesn't start, install FUSE 2 (`sudo apt install libfuse2` on Ubuntu 22.04 and newer) or use the tar.gz: unpack it
and run `./fielddex`. If the tar.gz version stops with a message about the "SUID sandbox helper", run once in its
folder: `sudo chown root:root chrome-sandbox && sudo chmod 4755 chrome-sandbox`.

## First start: your game files

Like PokeMMO, FielDex reads the Pokémon pictures, cries, Pokédex text, Town Maps and badge art from the game files you
already use, in their English versions. No game files come with FielDex. On first start, the **Game files** screen asks for them:

| Game | Needed? | Gives |
| --- | --- | --- |
| Black **or** White (`.nds`) | **Needed** | Pokémon pictures, cries, Pokédex text, Unova map and badges |
| FireRed (`.gba`, version 1.0) | Optional | Kanto and Sevii maps and badges |
| Emerald (`.gba`) | Optional | Hoenn map and badges |
| Platinum (`.nds`) | Optional | Sinnoh map and badges |
| HeartGold **or** SoulSilver (`.nds`) | Optional | Johto map; Johto and Kanto badges |

Choose them (several at once is fine), then **Read game files**. Nothing is copied or uploaded. After an update,
**Read the same files again** reads them in one tap.

## What it does

| Matchups and Pokédex | Team |
| --- | --- |
| <img src="docs/screenshots/pokedex.png" width="420" alt="The Pokédex tab"> | <img src="docs/screenshots/team.png" width="420" alt="The Team tab"> |
| **Scan** the opponent, type a name or pick its types: what hits it hard, its stats and abilities, and how your team lines up. All 649 Pokémon from Kanto to Unova, each entry read aloud. | Your party with level, nature, item, ability and moves. Fill a slot by scanning PokeMMO's summary screen. Tap a move to see what it hits hard. |
| **Map** | **Counters and Natures** |
| <img src="docs/screenshots/map.png" width="420" alt="The Map tab"> | <img src="docs/screenshots/counters.png" width="420" alt="The Counters tab"> |
| Town Maps for Kanto, Johto, Hoenn, Sinnoh, Unova and the Sevii Islands, with each region's gym badges: the leader, the gym's type, and what the badge unlocks in PokeMMO. | Tap-anywhere counters for encounters, horde hunts and EV training, and all 25 natures in one grid. |

**Scan** reads PokeMMO the way you see it: the top screen on a dual-screen handheld (with Android's OK to share the
screen), or the PokeMMO window on a PC or Mac. It never touches the game: it doesn't read PokeMMO's memory, press
buttons or change its files. **Auto-scan** scans by itself when a wild battle starts.

## Reporting a problem

Open an [issue](../../issues/new/choose) with your device or system, the FielDex version (from 1.20 on it is at the bottom of FielDex's Settings; before that, in the file name you downloaded)
and what happened. If Scan misreads something, turn on **Settings → Keep the last scan picture**, scan again, and
attach the saved picture. Crop out your in-game name if you'd rather not share it.

Have an idea? Use the *Suggest an idea* form. For a security problem, email instead: see [SECURITY.md](SECURITY.md).

## Privacy

FielDex never goes online, and has no account, analytics or ads. Your game files are read on your device and what's
read from them stays there. Scan looks at the screen only when you use it, and its pictures aren't saved unless you
turn on *Keep the last scan picture*. Full details: [fieldex.app/privacy](https://fieldex.app/privacy).

## Notice

FielDex is an unofficial fan tool. It is not affiliated with or endorsed by PokeMMO, Nintendo, Game Freak, Creatures
or The Pokémon Company, and it includes no game files. Pokémon, Pokémon names and PokeMMO are trademarks of their
owners.

This repository holds FielDex's downloads and bug reports, not its source code. FielDex is free to download and use, but
it isn't open source: © 2026 FielDex, all rights reserved. Please share a link rather than re-hosting the files.
Terms: [fieldex.app/terms](https://fieldex.app/terms). What changed: [CHANGELOG.md](CHANGELOG.md). Credits and licences:
[THIRD_PARTY.md](THIRD_PARTY.md).
