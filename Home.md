# SuperCleveRoid Macros

Enhanced macro addon for World of Warcraft 1.12.1 (Vanilla/Turtle WoW) with dynamic tooltips, conditional execution, and extended syntax.

## Requirements

| Mod | Required | Purpose |
|-----|:--------:|---------|
| [Nampower](https://gitea.com/avitasia/nampower/releases) (v3.0.0+) | ✅ | Spell queueing, DBC data, auto-attack events, `[casting]`/`[casttime]` via `SPELL_START_*` |
| [UnitXP_SP3](https://codeberg.org/konaka/UnitXP_SP3/releases) | ✅ | Distance checks, `[multiscan]` enemy scanning |
| [SuperWoW](https://github.com/balakethelock/SuperWoW) | ⚪ | `UNIT_CASTEVENT` for `[casting]` / `[casttime]` / `[channeltime]` on other units |

## Installation

1. Download and extract to `Interface/AddOns/SuperCleveRoidMacros`
2. **Recommended pfUI:** Use [me0wg4ming/pfUI](https://github.com/me0wg4ming/pfUI/tree/master) for full compatibility with macro spell scanning and action bar features

## Known Issues

- Unique macro names required (no blanks, duplicates, or spell names)
- Reactive abilities must be on action bars for detection
- Debuff time-left conditionals only work on own debuffs unless pfUI libdebuff or Cursive has data
- Macro line length: 261 characters max (MacroLengthWarn extension prevents crashes)

## Wiki Pages

- [[Quick Start]] — Basic syntax, multi-value logic, comparisons
- [[Slash Commands]] — All supported commands and priority macros
- [[Conditionals]] — Full conditional reference (player & target)
- [[Reference Tables]] — CC types, damage schools, stat types, swing types
- [[Features]] — Debuff timers, combo tracking, talent modifiers
- [[Overflow Buff Frame]] — Hidden buff display for 32+ buffs
- [[Immunity Tracking]] — Auto-learned NPC immunities
- [[Settings]] — Configuration and console commands
- [[Supported Addons]] — Compatible addons and integrations

## Credits

Based on [CleverMacro](https://github.com/DanielAdolfsson/CleverMacro) and [Roid-Macros](https://github.com/DennisWG/Roid-Macros).

MIT License
