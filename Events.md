# Events

## Event reference

| Event | Target | Direction param | SKSE source |
|---|---|---|---|
| `activate` | activated reference | — | `TESActivateEvent` |
| `equip` | equipped base object | `equipped` (1 = on, 0 = off) | `TESEquipEvent` |
| `kill` | victim | — | `ActorKill::Event` |
| `menu` | menu name | `opening` (1 = open, 0 = close) | `MenuOpenCloseEvent` |
| `container_changed` | base object | `count` (signed change) | `TESContainerChangedEvent` |
| `quest_stage` | quest | `stage` | `TESQuestStageEvent` |
| `cell_change` | cell | `entering` (1 = enter, 0 = leave) | `BGSActorCellEvent` |
| `level_increase` | — | `newLevel` | `LevelIncrease::Event` |

## Notes

- Only events where the **player** is the subject fire (`menu`, `quest_stage`,
  `level_increase` are inherently player/global). Events whose actor is not the player are
  filtered out.
- `cell_change`'s target is a **cell** (`TESObjectCELL`), not a reference. Match a specific
  cell with `"target": "MyMod.esp|0x..."`, or use a perk condition on **Subject**:
  `GetInCell(<cell>)`, `GetInCurrentLoc(<location>)`, `GetInZone(<keyword>)`.
- `container_changed` fires when an item enters or leaves the player's inventory; `count`
  is positive on pickup, negative on removal.

### Cells and locations

A cell is a `TESObjectCELL` (a `TESForm`, **not** a `TESObjectREFR`), so the condition target
falls back to the player. Condition on a cell/location two ways:

- **Specific cell** → JSON `target` = the cell form (the adapter resolves `cellID` and
  compares forms). No perk required.
- **Via perk conditions** → run on **`Subject`** (the player), not `Target`:
  `GetInCell(<cell>)`, `GetInCurrentLoc(<location>)`, `GetInZone(<keyword>)`
  (e.g. `LocTypeDungeon`).

These read the player's *current* position, so on `leave` events the player may already be
outside — gate on entry (`value: "x + entering"`, or match on enter).

## Registration

Only sinks for events referenced by at least one loaded rule are registered — unused event
types never construct a context or dispatch a lookup. The registration source per event:

| Source | Registration |
|---|---|
| `ScriptEventSourceHolder` events (`activate`, `equip`, `container_changed`, `quest_stage`) | `RE::ScriptEventSourceHolder::GetSingleton()->AddEventSink<T>(sink)` |
| `menu` | `RE::UI::GetSingleton()->AddEventSink<RE::MenuOpenCloseEvent>(sink)` |
| `cell_change` | `RE::PlayerCharacter::GetSingleton()->AsBGSActorCellEventSource()->AddEventSink(sink)` |
| `kill` | `RE::ActorKill::GetEventSource()->AddEventSink(sink)` |
| `level_increase` | `RE::LevelIncrease::GetEventSource()->AddEventSink(sink)` |

## Planned events (not yet implemented)

The event set is deliberately curated and extensible in code — each new event is one more
sink adapter with no schema change. Candidates deferred to a later phase: `open`/`close`,
`death`, `combat_start`/`combat_end`, `location_change`, `book_read`, `spell_cast`, `hit`,
`fast_travel`, `item_crafted`, `skill_increase`.
