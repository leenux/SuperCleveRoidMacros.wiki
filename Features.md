# Features

## Debuff Timer System

Auto-learns debuff durations from your casts. 335+ spells pre-configured.

```lua
/cast [nodebuff:Moonfire] Moonfire   -- Apply if missing
/cast [debuff:Moonfire<4] Moonfire   -- Refresh if < 4 sec left
/cast Wrath                          -- Filler
```

**Rank-specific matching:**
```lua
/cast [nodebuff:Moonfire(Rank_10)] Moonfire(Rank 10)  -- Only recast if YOUR rank is missing
/cast [nodebuff:Moonfire] Moonfire                     -- Any rank (backwards compatible)
```

**Notes:**
- Existence checks (`[nodebuff]`, `[debuff]`) detect ANY debuff on target
- Time-remaining checks (`[debuff:X<5]`) use internal tracking from your casts
- Stack checks (`[debuff:Fire_Vulnerability<#5]`) check debuff stack count
- Rank-specific checks (`[debuff:Moonfire(Rank_10)]`) match only the specified rank
- Shared debuffs (Sunder, Faerie Fire) are detected from any source
- [Cursive](https://github.com/pepopo978/Cursive) provides GUID-based tracking with better accuracy (handles target switching, pending casts, debuff cap)

## NPC Danger / Static Immunities (DB)

Pre-built creature lists from the world DB (`gen_npc_traits.py` → `NpcTraits.lua`). Match by creature ID (SuperWoW / ClassicAPI) with name fallback. Distinct from runtime-learned `[immune:]`.

| Conditional | Meaning |
|-------------|---------|
| `[danger:fear]` | NPC can cast Fear/Horror — Fear Ward / Tremor Totem |
| `[danger:disarm]` | NPC can cast Disarm — weapon chain |
| `[npcimmune:disarm\|fear\|bleed\|poison\|taunt]` | DB marks immune (mechanic mask / type rules) |
| `[nodanger:…]` / `[nonpcimmune:…]` | Negated forms |

```lua
/cast [danger:fear] Fear Ward
/cast [nonpcimmune:bleed] Rend
/cast [nonpcimmune:taunt] Taunt
```

**poison** = Nature school immune **or** creature type Undead/Mechanical (poison has no DBC mechanic). Regenerate after DB updates: `python addons/SuperCleveRoidMacros/gen_npc_traits.py`.

## Ranged Clip Prevention

Prevents cast-time spells from delaying your next ranged auto-shot.

```lua
/cast [norangedclip] Aimed Shot    -- Only cast if it won't clip auto-shot
/cast Auto Shot                    -- Fall back to auto
```

For hunters with SuperWoW/Nampower `GetCurrentCastingInfo`, `[norangedclip]` matches CastNoClip: true whenever Auto Shot is **not** in aim windup (`casting=1`, auto/vis id 75). Aimed/Steady may exceed weapon speed, so a remaining≥cast check would permanently block them during a normal reload. `[midshot]` / `[nomidshot]` expose that same windup flag. Without `GetCurrentCastingInfo`, cast-time spells fall back to SP_SwingTimer remaining ≥ cast time.

`[rangedclip]` is the negated form (true when casting WOULD clip).

## Target Cast / Channel Timing

`[casting]`, `[casttime]`, and `[channeltime]` read the **unit's** cast bar (default `@target`, supports `@unit` and `[multiscan]`).

- Data comes from SuperWoW `UNIT_CASTEVENT` and/or Nampower `SPELL_START_*` (pfUI 7.6+ `libdebuff_casts` when present).
- If the unit is not casting, `[casttime:<N]` is **false** (remaining time is not treated as `0`).
- `[casttime]` covers normal casts and channels (interrupt-friendly); `[channeltime]` is channels only.
- Not the same as `[spellcasttime]` (your spell's tooltip cast time) or `[selfcasting]` (player only).

```lua
/cast [multiscan:nearest,harm,casting,casttime:<1,nocooldown] Earth Shock
```

Full reference: [[Conditionals]].

## Combo Point Tracking

Tracks finisher durations (Rip, Rupture, Kidney Shot) accounting for combo points spent.

## Talent & Equipment Modifiers

Automatically adjusts tracked durations for talents (Imp. Gouge, Taste for Blood, etc.) and equipment (Idol of Savagery).

## Special Mechanics (TWoW)

- **Carnage** (Druid): Detects Rip/Rake refresh from Ferocious Bite proc
- **Molten Blast** (Shaman): Flame Shock refresh detection
- **Conflagrate** (Warlock): Immolate reduction tracking
- **Dark Harvest** (Warlock): DoT acceleration compensation

## Macro Syntax Checker

Validates macro syntax and reports errors for unknown conditionals, malformed brackets, unrecognized commands, and more.

```lua
/macrocheck              -- Check all macros
/macrocheck MyMacro      -- Check a specific macro by name
/macrocheck all          -- Check all macros (explicit)
/cleveroid macrocheck 0  -- Disable syntax checker
/cleveroid macrocheck 1  -- Re-enable syntax checker (default)
```

The MacroErrorUI extension provides real-time visual feedback directly in the macro editor. Incompatible with SuperMacro.

### Error Highlights (Red)

Lines with syntax errors are highlighted in red. An error summary panel below the macro frame shows details for each error (unknown conditionals, malformed brackets, unrecognized commands, etc.).

### Conditional Highlights (Green)

When the macro editor is open, the addon evaluates your macro's conditionals every 0.5 seconds against live game state and highlights the currently passing alternative in green.

```lua
#showtooltip
/cast [nocooldown]Bloodthirst;Whirlwind
```

- While Bloodthirst is off cooldown: `[nocooldown]Bloodthirst` is highlighted green
- While Bloodthirst is on cooldown: `Whirlwind` is highlighted green instead

This works with all conditional commands (`/cast`, `/use`, `/equip`, `/startattack`, `/stopattack`, `/stopmacro`, etc.) and any conditional — buffs, debuffs, health, stance, modifiers, targeting, and more.

**Rules:**
- Only lines with at least one `[...]` conditional block are highlighted — purely unconditional lines (e.g., `/cast Whirlwind`) show no green
- The first passing alternative in each line is highlighted (left-to-right, separated by `;`)
- Unconditional fallbacks (e.g., the `Whirlwind` after `;`) highlight when all preceding conditional alternatives fail
- Red error highlights take priority — if a line has a syntax error, no green is shown for that line
- `?` tooltip-hide prefixes are ignored during evaluation so hidden alternatives still get highlighted
