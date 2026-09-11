# Configuration — `GlobalRules.json`

`Data/SKSE/Plugins/GlobalRules.json` is **auto-generated** on first start (if missing) and
**never overwritten** afterwards. Edit it to taste.

```json
{
  "enabled": true,
  "debug": false,
  "logChanges": true,
  "logLevel": "info",
  "dryRun": false,
  "rulesDirectory": "GlobalRules",
  "debugGlobal": ""
}
```

## Config reference

| Field | Type | Default | Meaning |
|---|---|---|---|
| `enabled` | bool | `true` | Master switch. `false` = load nothing, register nothing. |
| `debug` | bool | `false` | Log every rule's PASS/FAIL (verbose). |
| `logChanges` | bool | `true` | Log every global write (`old -> new`). |
| `logLevel` | string | `"info"` | `trace` / `debug` / `info` / `warn` / `error`. `debug:true` forces at least `debug`. |
| `dryRun` | bool | `false` | Evaluate + log, but **never write** globals. Great for testing. |
| `rulesDirectory` | string | `"GlobalRules"` | Subfolder (under `Plugins/`) to read rules from. |
| `debugGlobal` | string | `""` | Optional global; if non-zero in-game, forces debug on. Toggle with `set <global> to 1`. |

> `rulesDirectory` is resolved relative to the plugin directory
> (`Data/SKSE/Plugins/`). The default `"GlobalRules"` therefore reads
> `Data/SKSE/Plugins/GlobalRules/*.json`.

See [[Testing and Debugging]] for how these interact with logging.
