# Worked Examples

> These use `MyMod.esp` placeholders — replace them with your own plugin/forms. To author the
> perks/globals you need a plugin + the Creation Kit (or xEdit).

Each example shows the JSON rule and, where relevant, the Creation Kit condition it relies
on. "CK perk" means: create a Perk record with that condition under its top-level condition
list.

### 1 — Counter on activate (exact target, no perk)

Increment `GLOB_LydiaAffinity` every time you talk to Lydia.

```json
{ "event": "activate", "target": "Skyrim.esm|0x000A2C94",
  "global": "MyMod.esp|GLOB_LydiaAffinity", "value": "x + 1" }
```

No perk = always true; the exact target does the filtering. (Equivalent wildcard form:
`"target": "*"` plus a perk `Target → GetIsID(Lydia) == 1` — pick **one**, don't encode the
same condition twice.)

### 2 — Category filter via perk (NPC kills only)

```json
{ "event": "kill", "target": "*", "perk": "MyMod.esp|CND_VictimIsNPC",
  "global": "MyMod.esp|GLOB_MurderCount", "value": "x + 1" }
```

**CK perk `CND_VictimIsNPC`:** condition `Target → HasKeyword(ActorTypeNPC) == 1`.

### 3 — Level-up reward (overwrite, not increment)

```json
{ "event": "level_increase", "target": "*",
  "global": "MyMod.esp|GLOB_RewardPoints", "value": "newLevel * 3" }
```

Each level-up sets reward points to `newLevel × 3` (replaces the old value). Omitted `perk` =
always true.

### 4 — Count dungeon entries only (direction param)

```json
{ "event": "cell_change", "target": "*", "perk": "MyMod.esp|CND_InDungeon",
  "global": "MyMod.esp|GLOB_DungeonsEntered", "value": "x + entering" }
```

**CK perk `CND_InDungeon`:** condition `Subject → GetInZone(LocTypeDungeon) == 1`.
`entering` is 1 on enter, 0 on leave, so the counter only rises on entry.

### 5 — Inverted condition (penalty when *not* a member)

```json
{ "event": "activate", "target": "*", "perk": "MyMod.esp|CND_InThievesGuild",
  "invert": true, "global": "MyMod.esp|GLOB_Heat", "value": "x + 1" }
```

**CK perk `CND_InThievesGuild`:** condition `Subject → GetInFaction(ThievesGuildFaction) == 1`.
`invert: true` flips the result, so the rule fires when you are **not** in the guild.

### 6 — Menu event (barter fee by speech)

```json
{ "event": "menu", "target": "BarterMenu", "perk": "MyMod.esp|CND_Speech50",
  "global": "MyMod.esp|GLOB_HaggleBonus", "value": "speech * 0.02" }
```

**CK perk `CND_Speech50`:** condition `Subject → GetActorValue(Speech) >= 50`.
When the barter menu opens, if Speech ≥ 50, `GLOB_HaggleBonus = speech × 0.02`.

### 7 — Inventory mirror (container_changed delta)

Keep a global equal to how many sweetrolls you hold.

```json
{ "event": "container_changed", "target": "Skyrim.esm|0x00064B43",
  "global": "MyMod.esp|GLOB_SweetrollCount", "value": "x + count" }
```

`count` is the signed change (+ on pickup, − on removal), so `x + count` tracks the total.

### 8 — Last-write-wins (quest chapter)

```json
[
  { "event": "quest_stage", "target": "MyMod.esp|MQ00",
    "global": "MyMod.esp|GLOB_Chapter", "value": "1" },
  { "event": "quest_stage", "target": "MyMod.esp|MQ00", "perk": "MyMod.esp|CND_Stage20",
    "global": "MyMod.esp|GLOB_Chapter", "value": "2" }
]
```

At stage 20 both match; the second (later) rule wins → `2`. Could also be one rule with
`"value": "if(stage >= 20, 2, 1)"`.

### 9 — Equipment state mirror (boolean direction)

```json
{ "event": "equip", "target": "MyMod.esp|0x000D62",
  "global": "MyMod.esp|GLOB_SetBonusActive", "value": "if(equipped, 1, 0)" }
```

`equipped` is 1 when the item is put on and 0 when taken off — the global tracks a boolean
state. `value` is a numeric expression; nothing string-like is stored.

### 10 — Relationship gain on interaction

```json
{ "event": "activate", "target": "*", "perk": "MyMod.esp|CND_IsFriend",
  "global": "MyMod.esp|GLOB_FriendBonus", "value": "x + 1" }
```

**CK perk `CND_IsFriend`:** condition `Target → GetRelationshipRank(Subject) >= 2` (Friend or
better). Activating any NPC who already considers you a friend grants a bonus.

### 11 — Compound expression with decay

```json
{ "event": "level_increase", "target": "*",
  "global": "MyMod.esp|GLOB_Focus", "value": "x * 0.9 + level" }
```

On each level-up, focus decays 10% then adds the new level — shows `x`, player stats, and
event params combined.

### 12 — Specific cell via JSON target (no perk)

```json
{ "event": "cell_change", "target": "MyMod.esp|0x0001A2B3",
  "global": "MyMod.esp|GLOB_VisitedBreezehome", "value": "1" }
```

Fires when the event's cell is that form. To act only on entry, use
`"value": "if(entering, 1, x)"` or add a perk condition `Subject → GetInCell(<cell>) == 1`.
