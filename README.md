<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/logo-horizontal-en-dark.png"><img src="images/logo-horizontal-en.png" alt="MehdiModsFM" width="360"></picture></p>

<p align="center"><b>English</b> · <a href="README.fr.md">Français</a></p>

# DNA Club: your club rules, your saves

Play by your own club rules: generate native `.fmf` player search filters and set regional or squad restrictions locally on Windows, with zero telemetry. For Football Manager 27.

**[Download DNA Club v1.0.0](https://github.com/LAFAYMehdi/DNA-Club/releases/latest)** (Windows 10 / 11, 64-bit) · Tested with FM27 27.2.1

![DNA Club interface](images/outil-interface-en.webp)

## Included modules

**Player search filter builder** — creates ready-to-load `.fmf` files in your Documents folder, without any other software.
- Positions, roles, age bracket, preferred foot
- Contract expiry date, max transfer value and max weekly wage
- Regional homegrown / birth city rules and custom template import

**Custom rules and challenge presets** — transfer restrictions, wage caps, age limits or Starting XI rules, kept in memory only.
- Territory, single nation, multi-nation allow or ban, zero transfers
- 36 challenge presets (30 ready, 6 partial: each card lists what remains manual), in English or French
- Closing the game restores its normal behaviour

![Challenge presets](images/outil-prereglages-en.webp)

## Install

1. Download `DNA-Club-v1.0.0-win64.zip` from [Releases](https://github.com/LAFAYMehdi/DNA-Club/releases/latest).
2. Right-click the zip, choose *Extract All*. Keep the whole `DNA-Club` folder together.
3. Run `DNA-Club.exe`. Nothing else to install.
4. If Windows shows "Windows protected your PC", check the SHA-256 below, then click *More info* and *Run anyway*.
5. Pick a preset (or a club and a rule), then click *Apply and launch FM27*.
6. Create or load your save **after** the rule is applied.

## Check your download

The application is not digitally signed, so SmartScreen or your antivirus may warn you. In PowerShell:

```powershell
certutil -hashfile DNA-Club-v1.0.0-win64.zip SHA256
```

```text
1498bef19e53a851424b09c8ed40c70a5ed94450ff900c78f2691bd9440c3c47  DNA-Club-v1.0.0-win64.zip
4bb8b767bdf462844759132901971a461c9909e7e9cf2ae5813476d622d70fbc  DNA-Club/DNA-Club.exe
```

## Good to know

- FM27 remembers a player's eligibility once you have opened their profile: apply the rule before loading your save.
- Scouts and staff can still recommend players who do not match your rule.
- Known issue: the scout filter prepared from a territory rule can list the wrong youth-training clubs. Check them before using it.
- On a game version that the tool does not recognise, it refuses to apply the rule without changing anything.
- Single-player and offline use, at your own risk. Keep backups of your saves.

## Help

- [Report a bug](https://github.com/LAFAYMehdi/DNA-Club/issues/new?labels=bug)
- [Suggest an improvement](https://github.com/LAFAYMehdi/DNA-Club/issues/new?labels=enhancement)
- [Request a preset](https://github.com/LAFAYMehdi/DNA-Club/issues/new?labels=preset)

## Terms

Free for personal, offline, single-player use. Redistribution, mirroring, resale or commercial reuse without written permission is forbidden. Provided "as is", without warranty. See [LICENSE](LICENSE).

MehdiModsFM is an independent, non-commercial project, not affiliated with Sports Interactive or SEGA. Football Manager and FM27 are trademarks of their respective owners. Illustrations are faceless and decorative; anyone concerned can ask for removal through an issue.
