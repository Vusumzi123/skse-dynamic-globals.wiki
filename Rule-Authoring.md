# Rule Authoring

## Rule files

Each `*.json` file in the rules directory is a **JSON array of rule objects**. All files are
loaded (sorted by filename); rules are evaluated in order. When several rules match the same
event, **the last one to write a global wins**.

```json
[
  {
    "event": "kill",
    "target": "*",
    "perk": "MyMod.esp|CND_VictimIsNPC",
    "global": "MyMod.esp|GLOB_MurderCount",
    "value": "x + 1"
  }
]
```

## Rule fields

| Field | Required | Type | Meaning |
|---|---|---|---|
| `event` | yes | string | Event name (see [[Events]]) |
| `target` | no | string | Form identifier or `*`; **omitted = `*`** (any). Menu events use the menu name. |
| `perk` | no | string | Perk whose conditions are evaluated. **Omitted = always true.** |
| `invert` | no | bool | Fire when the perk conditions **fail** (default `false`) |
| `global` | yes | string | Global to write |
| `value` | yes | string | Constant (`"1"`) or expression (`"x + level * 0.5"`) |

Invalid rules (unresolvable form, wrong type, bad expression) are **logged and skipped**;
the rest of the file still loads.

> **`value` is always a numeric expression.** A `TESGlobal` stores only a number (`float`),
> regardless of its type (short/long/float). A token like `equipped` is a **variable** that
> evaluates to `1`/`0`, not a string literal. Write `"if(equipped, 1, 0)"` when you want the
> intent to be explicit.

## Form identifiers

Three formats are accepted for `target`, `perk`, and `global`:

| Format | Example | Meaning |
|---|---|---|
| Plugin + local FormID | `MyMod.esp\|0x000ABC` | Most precise; recommended |
| Plugin + EditorID | `MyMod.esp\|CND_IsWeapon` | EditorID scoped to that plugin |
| Bare EditorID | `CND_IsWeapon` | Convenience; may be ambiguous |

Resolution details:

- Form identifiers are resolved **once at load** (`kDataLoaded`), after all plugins are
  loaded.
- Type validation: `global` → `TESGlobal`, `perk` → `BGSPerk`, `target` → `TESForm`.
- `Plugin.esp|0xLOCALID` resolves via `TESDataHandler::LookupForm` and **always works**.
- Prefer `Plugin.esp|0xLOCALID` when EditorIDs may collide.

> **EditorID resolution is best-effort.** `LookupByEditorID` only works for form types the
> engine natively caches — `GLOB`, `KYWD`, `RACE`, `QUST`, `CELL`, `WRLD`, and a few others.
> Perks, spells, armors, weapons, etc. resolve by EditorID **only if powerofthree's Tweaks is
> installed** (it hooks `SetFormEditorID` to cache the uncached types). GlobalRules logs at
> startup whether po3 Tweaks is present. When it is absent, use the FormID format for those
> types. FormID refs always work and are the recommended, dependency-free choice.

## `target` vs `perk` — division of labor

`target` and `perk` answer different questions — do **not** encode the same condition in both.

| Mechanism | Answers | Use it for |
|---|---|---|
| `target` | *Which form is this event about?* | A cheap, exact pre-filter. Omitted = `*` (any). |
| `perk` (conditions) | *Is this a valid situation?* | Rich, CK-authored logic: factions, stats, keywords, relationships, location, AND/OR groups. |

- **Exact thing, no extra logic** → set `target`, omit `perk`.
- **Category / complex logic** → `target: "*"`, put the logic in the perk.
- **Both** → only when they check *different* things (e.g. `target` = a specific NPC as a
  fast filter, `perk` = `Subject → GetLevel >= 20`). Never re-check the target in the perk.

## Mechanics worth remembering

- **Wildcard `*`** = any target; pair with a perk to narrow. **Exact form** = fast pre-filter.
- **`invert`** = fire on condition failure.
- **Multiple matches** = all evaluated in file order, **last write wins**.
- **`perk` omitted** = always true; **`target` omitted** = `*`.
- **Non-ref targets** (`menu`, `cell_change`, `level_increase`) → the condition target falls
  back to the player; the real target is still available (`targetName`, params,
  `targetFormID`).
- **`value` is always a numeric expression** — globals never hold strings.
