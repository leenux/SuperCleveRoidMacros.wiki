# Supported Addons

## Unit Frames

[pfUI](https://github.com/me0wg4ming/pfUI), LunaUnitFrames, XPerl, Grid, CT_UnitFrames, agUnitFrames, and more

## Action Bars

Blizzard, [pfUI](https://github.com/me0wg4ming/pfUI), Bongos, Discord Action Bars

## Integrations

| Addon | Conditional/Command | Notes |
|-------|---------------------|-------|
| [SP_SwingTimer](https://github.com/jrc13245/SP_SwingTimer) | `[swingtimer:>80]`, `[rangedtimer:>80]`, `[noslamclip]`, `[norangedclip]` (no Quiver) | Melee/ranged swing %; cast-time remaining≥cast fallback |
| [Quiver](https://github.com/odinthor/Quiver) | `[midshot]` / `[nomidshot]`, `[norangedclip]` | Hunter windup (`PredMidShot`); norangedclip = not midshot (CastNoClip) |
| [TWThreat](https://github.com/MarcelineVQ/TWThreat) | `[threat:>90]` | Elite targets in party/raid only |
| [TimeToKill](https://github.com/jrc13245/TimeToKill) | `[ttk:<10]`, `[tte:<5]` | Time to kill/execute |
| [QuickHeal](https://github.com/jrc13245/QuickHeal) | `/quickheal`, `/qh` | Smart healing |
| [Cursive](https://github.com/pepopo978/Cursive) | `[cursive:Rake>3]` | GUID-based debuff timing |
| [MonkeySpeed](https://github.com/jrc13245/MonkeySpeed) | `[moving:>100]` | Speed % |
| [ClassicFocus](https://github.com/wtfcolt/Addons-for-Vanilla-1.12.1-CFM/tree/master/ClassicFocus) | `@focus` | Focus target support |
| [SuperMacro](https://github.com/jrc13245/SuperMacro-turtle-SuperWoW) | — | Extended macro support |
| [SuperWoW](https://github.com/balakethelock/SuperWoW) | `[casting]`, `[casttime]`, `[channeltime]` | `UNIT_CASTEVENT` tracks other units' cast bars (also covered by Nampower `SPELL_START_*`) |
| HunterSpam (this repo) | `/hsshot`, `/hsfill` | Shot clock / mintta / hunter priority. SCRM only bridges these under `/firstaction` (see addon README); does not own the rotation. |

> **Note:** For pfUI users, the [me0wg4ming/pfUI fork](https://github.com/me0wg4ming/pfUI) includes native SuperCleveRoidMacros integration for proper cooldown, icon, and tooltip display on conditional macros. pfUI 7.6+ `libdebuff_casts` can also feed `[casting]` / `[casttime]` tracking.
