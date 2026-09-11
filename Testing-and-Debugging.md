# Testing & Debugging

## Dry-run (safe testing)

1. Set `"dryRun": true` and `"logChanges": true` to watch what rules *would* do without
   touching anything.
2. Flip `"debug": true` (or set your `debugGlobal` to 1 in-game) for per-rule PASS/FAIL.
3. Watch the log: `Documents/My Games/Skyrim Special Edition/SKSE/GlobalRules.log`.

## What gets logged

| Level | When | Example |
|---|---|---|
| `info` | Load summary | `loaded 3 rule(s) from 1 file(s)` / `GlobalRules: 3 rule(s) indexed across 2 event type(s)` |
| `info`/`warn`/`error` | Form resolution | `unresolved form ... (skipped)` |
| `debug` | Rule evaluated (when `debug`) | `event=kill target=Bandit rule=#0 perk=CND_VictimIsNPC PASS` |
| `info` | Global change (when `logChanges`) | `GLOB_MurderCount [0x01000D62]: 3 -> 4  (expr "x + 1")` |
| `info` | Dry-run intended change | `[dry-run] GLOB_MurderCount [0x01000D62]: 3 -> 4  (expr "x + 1")` |
| `warn` | Non-finite result | `rule #N ... produced a non-finite value; write skipped` |

The **global-change** line is the key one: it prints the global's name + FormID, the old
value, the new value, and the expression that produced it.

Expected lines in a working session:

```
[info] loaded 3 rule(s) from 1 file(s)
[info] GlobalRules: 3 rule(s) indexed across 2 event type(s)
[debug] event=kill target=Bandit rule=#0 perk=CND_VictimIsNPC PASS
[info]   GLOB_MurderCount [0x01000D62]: 3 -> 4  (expr "x + 1")
```

## Debug mode behavior

- `logChanges` (default `true`) logs each write at `info`.
- `debug` adds per-rule PASS/FAIL lines at `debug`.
- `debugGlobal` lets a `TESGlobal` force debug on at runtime (`set <global> to 1`).
- `dryRun` logs the intended change but never writes.
- `debug: true` forces the effective log level to at least `debug`.
- Non-finite results (`NaN`/`Inf`) are never written; they are logged as warnings and the
  global is left unchanged.

## Log location

Standard SKSE log: `Documents/My Games/Skyrim Special Edition/SKSE/GlobalRules.log`.

Under **Proton**, it lives inside the prefix, e.g.:
`…/compatdata/<appid>/pfx/drive_c/users/steamuser/Documents/My Games/Skyrim Special Edition/SKSE/GlobalRules.log`.

## In-game console helpers

- `show <global>` — read a global
- `set <global> to <v>` — set a global
- `set GRT_Debug to 1` — runtime debug toggle (if `debugGlobal` is configured)
- `player.advskill <skill> <n>` then confirm each banked level in `Tab → Skills` — trigger a
  real level-up (`player.advlevel` does **not** fire `level_increase`)
- `setstage <quest> <n>`, `coc <cell>`, `player.addfac/removefac <faction> <rank>`
