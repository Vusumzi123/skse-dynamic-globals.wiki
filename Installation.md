# Installation

## Requirements

- Skyrim SE/AE with **SKSE64** for your game version.
- The **Address Library for SKSE Plugins**.
- Any perk/global forms you reference must already exist (authored in the Creation Kit or
  xEdit).
- **powerofthree's Tweaks** (optional) — see the EditorID note in [[Rule Authoring]].

## Steps

1. Copy `GlobalRules.dll` into:
   `…/Skyrim Special Edition/Data/SKSE/Plugins/`
2. Launch the game once (or until the main menu). The plugin **auto-creates**
   `Data/SKSE/Plugins/GlobalRules.json` with defaults.
3. Create your rule files in `Data/SKSE/Plugins/GlobalRules/`.

Resulting layout:

```
Data/SKSE/Plugins/
  GlobalRules.dll
  GlobalRules.json          # created automatically
  GlobalRules/
    my-rules.json           # your rules (any *.json filename)
```

## Verifying it loaded

After launching, check the log at
`Documents/My Games/Skyrim Special Edition/SKSE/GlobalRules.log`. A healthy startup prints
something like:

```
[info] GlobalRules plugin v1.2.0 loaded
[info] loaded 3 rule(s) from 1 file(s)
[info] GlobalRules: 3 rule(s) indexed across 2 event type(s)
[info] GlobalRules: initialized
```

It also logs whether powerofthree's Tweaks was detected (relevant only if you use EditorID
references for perks).

> **Note:** the plugin never overwrites your `GlobalRules.json` — it is only written when
> missing. See [[Configuration]].
