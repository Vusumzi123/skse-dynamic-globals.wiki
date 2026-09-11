# Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Nothing happens | Check `"enabled": true`; confirm forms resolve (look for `unresolved` warnings in the log). |
| Rule skipped on load | Wrong form type (`global` must be a Global, `perk` a Perk) or bad expression. |
| Perk never passes | The condition's `Subject`/`Target` must match how the engine calls it (Subject = player, Target = event target). |
| Cell/location conditions don't work | Run them on **Subject** (cells aren't references, so `Target` falls back to the player). |
| Globals reset on reload | Confirm the co-save is active (no `serialization interface unavailable` error in the log). |
| Non-finite value | Your expression produced NaN/Inf (e.g. divide by zero) — the write is skipped with a warning. |
| Perk EditorID won't resolve | `BGSPerk` isn't natively cached by the engine — install powerofthree's Tweaks, or reference the perk by FormID (`Plugin.esp\|0x...`). See [[Rule Authoring]]. |
| `level_increase` doesn't fire on `player.advlevel` | `advlevel` bypasses `LevelIncrease::Event`. Trigger a real level-up via `player.advskill …` and confirm in `Tab → Skills`. |
