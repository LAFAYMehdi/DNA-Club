<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/logo-horizontal-en-dark.png"><img src="images/logo-horizontal-en.png" alt="MehdiModsFM" width="360"></picture></p>

<p align="center"><b>English</b> · <a href="README.fr.md">Français</a></p>

# DNA Club: your club rules, your saves

Play by your own club rules: generate native `.fmf` player search filters and set regional or squad restrictions locally on Windows, with zero telemetry. For Football Manager 27.

**[Download DNA Club v1.1.0](https://github.com/MehdiModsFM/DNA-Club/releases/latest)** (Windows 10 / 11, 64-bit) · [Official website](https://mehdimodsfm.com/dna-club) · Tested with FM27 27.2.1 (Steam & Xbox Game Pass; Epic Games support added)

![DNA Club interface](images/outil-interface-en.webp)

## Included modules

**Player search filter builder** — creates ready-to-load `.fmf` files in your Documents folder, without any other software.
- Positions, roles, age bracket, preferred foot
- Contract expiry date, max transfer value and max weekly wage
- Regional homegrown / birth city rules and custom template import

**Custom rules and challenge presets** — transfer restrictions, wage caps, age limits or Starting XI rules, kept in memory only.
- Territory, single nation, multi-nation allow or ban, zero transfers
- Optional **Release non-eligible club players** (first team + youth) with preview & confirmation once your save is loaded
- 36 challenge presets (30 ready, 6 partial: each card lists what remains manual), in English or French
- Closing the game restores its normal behaviour

<p align="center"><img src="images/outil-regles-en.webp" alt="Adding a rule" width="640"></p>

## Install

1. Download `DNA-Club-v1.1.0-win64.zip` from [Releases](https://github.com/MehdiModsFM/DNA-Club/releases/latest).
2. Right-click the zip, choose *Extract All*. Keep the whole `DNA-Club` folder together.
3. Run `DNA-Club.exe`. Nothing else to install.
4. If Windows shows "Windows protected your PC", check the SHA-256 below, then click *More info* and *Run anyway*.
5. Pick a preset (or a club and a rule), then click *Apply and launch FM27*.
6. Create or load your save **after** the rule is applied.

## Check your download

The application is not digitally signed, so SmartScreen or your antivirus may warn you. In PowerShell:

```powershell
certutil -hashfile DNA-Club-v1.1.0-win64.zip SHA256
```

```text
5de11ff145050a15917399f42d56d951b653ba3587a3792c831a9380ba087823  DNA-Club-v1.1.0-win64.zip
be2c6d43455080587fec83fdf887f9d5e2b2491d10c4d4c7d2427d42a478df8e  DNA-Club/DNA-Club.exe
```

## Good to know

- FM27 remembers a player's eligibility once you have opened their profile: apply the rule before loading your save.
- Scouts and staff can still recommend players who do not match your rule.
- To include youth-training clubs in a search filter, load your career in FM27 first (club IDs depend on the save's loaded leagues). Birth cities work even when the game is closed.
- On a game version that the tool does not recognise, it refuses to apply the rule without changing anything.
- Single-player and offline use, at your own risk. Keep backups of your saves.

## Help

- [Report a bug](https://github.com/MehdiModsFM/DNA-Club/issues/new?labels=bug)
- [Suggest an improvement](https://github.com/MehdiModsFM/DNA-Club/issues/new?labels=enhancement)
- [Request a preset](https://github.com/MehdiModsFM/DNA-Club/issues/new?labels=preset)

## Terms

Free for personal, offline, single-player use. Redistribution, mirroring, resale or commercial reuse without written permission is forbidden. Provided "as is", without warranty. See [LICENSE](LICENSE).

MehdiModsFM is an independent, non-commercial project, not affiliated with Sports Interactive or SEGA. Football Manager and FM27 are trademarks of their respective owners. Illustrations are faceless and decorative; anyone concerned can ask for removal through an issue.
