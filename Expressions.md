# Expressions

`value` is always a math expression (or a constant). Expressions are compiled **once at
load** via `tinyexpr` and evaluated per event with live values.

## Variables

| Variable | Meaning |
|---|---|
| `x` | current value of the target global |
| `level` | player level |
| `gold` | player gold |
| `health`, `magicka`, `stamina` | player actor values |
| `carryweight` | carry weight actor value |
| `speech` | speech actor value |
| `count` | `container_changed` item delta |
| `stage` | `quest_stage` stage |
| `newLevel` | `level_increase` new level |
| `equipped`, `opening`, `entering` | direction params (1/0) |
| `targetFormID` | numeric FormID of the event target (0 if none) |

## Custom functions

`min(a,b)`, `max(a,b)`, `clamp(v,lo,hi)`, `round(v)`, `if(c,a,b)`, `mod(a,b)`.

## Built-ins (from tinyexpr)

`abs`, `sqrt`, `pow`, `exp`, `log`, `log10`, `floor`, `ceil`, `sin`, `cos`, `tan`, plus
constants `pi`, `e`. Note `log` is the **natural** logarithm (`ln` is an alias).

## Behavior

- A value with no operators/variables is detected as a constant and evaluated once (no
  per-event work).
- Variables are bound to stable storage and updated before each evaluation; the compiled
  expression is reused across events (no recompile per fire).
- A **non-finite** result (`NaN`/`Inf`, e.g. divide by zero) is never written — the write is
  skipped and a warning logged, leaving the global unchanged.

## Examples

| Expression | Meaning |
|---|---|
| `"1"` | constant 1 |
| `"x + 1"` | increment by 1 |
| `"newLevel * 3"` | 3 × new level |
| `"if(entering, 1, x)"` | 1 on enter, keep current otherwise |
| `"clamp(x + count, 0, 100)"` | keep the value in `[0, 100]` |
| `"x * 0.9 + level"` | decay 10%, then add level |
