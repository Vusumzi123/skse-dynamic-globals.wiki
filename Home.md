# GlobalRules

> An SKSE plugin for Skyrim SE/AE that lets modders **change global variables when game
> events happen, gated by perk conditions** — no Papyrus scripts, no recompiled code.
> Everything is configured through JSON files.

GlobalRules turns the "react to game state" pattern into data. Instead of writing Papyrus
scripts or a bespoke SKSE plugin, you author a **Perk** (used purely as a reusable container
of Creation Kit conditions) and a **Global**, then write a short JSON rule connecting them to
a game event.

```
on <event> for <target>, if <perk>'s conditions pass, set <global> = <value|expression>
```

```json
{
  "event": "activate",
  "target": "*",
  "perk": "MyMod.esp|CND_IsFriend",
  "global": "MyMod.esp|GLOB_FriendBonus",
  "value": "x + 1"
}
```

*When the player activates anything, and `CND_IsFriend`'s conditions pass, add 1 to
`GLOB_FriendBonus`.* The perk's conditions run with **Subject = the player** and
**Target = the activated object** — and the perk does **not** need to be assigned to anyone.

## Requirements

- Skyrim SE/AE with **SKSE64** for your game version.
- The **Address Library for SKSE Plugins**.
- Perk/Global forms referenced by your rules must already exist (authored in the Creation
  Kit or xEdit).
- **powerofthree's Tweaks** (optional) — required only if you want to reference *perks* (and
  other non-natively-cached form types) by EditorID. See [[Rule Authoring]].

## Quick start

1. Copy `GlobalRules.dll` into `…/Skyrim Special Edition/Data/SKSE/Plugins/`.
2. Launch the game — the plugin auto-creates `GlobalRules.json`.
3. Add your rule files to `…/Data/SKSE/Plugins/GlobalRules/`.

See [[Installation]] for the full walkthrough.

## Features

- **Config-driven** — rules and settings are JSON, editable at runtime.
- **Perk-as-condition-container** — reuse CK conditions (factions, stats, keywords,
  relationships, AND/OR groups).
- **Negation** — fire when conditions *fail* (`invert`).
- **Wildcard or exact targets**.
- **Math expressions** — `x + level * 0.5`, plus `min`/`max`/`clamp`/`round`/`if`/`mod`.
- **Player-scoped variables** — `level`, `gold`, `health`, `magicka`, `stamina`,
  `carryweight`, `speech`, event params, `targetFormID`.
- **Last-write-wins** — matching rules run in file order.
- **Persistence** — globals survive save/load via the game save **and** an SKSE co-save.
- **Debug mode** and **dry-run**.

## Documentation

- [[Overview]] — what it does and why
- [[Installation]] — get it running
- [[Configuration]] — `GlobalRules.json` reference
- [[Rule Authoring]] — write rules + form identifiers
- [[Events]] — the event reference
- [[Expressions]] — variables, functions, expressions
- [[Worked Examples]] — copy-paste recipes
- [[Testing and Debugging]] — dry-run, logs, verification
- [[Troubleshooting]] — common problems
- [[Architecture]] — internals
- [[Building from Source]] — cross-compile it yourself

## Status & license

- Latest release: **v1.2.0** — https://github.com/Vusumzi123/skse-dynamic-globals/releases/latest
- License: **GPL-3.0**
