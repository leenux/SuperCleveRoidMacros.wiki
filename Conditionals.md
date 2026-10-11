# Conditionals Reference

All conditionals support negation with `no` prefix unless noted. Some have semantic opposites: `help`/`harm`, `alive`/`dead`, `isplayer`/`isnpc`, `inrange`/`outrange`.

**Table columns:**
- **Description** — what the conditional checks
- **No** — supports `no` prefix negation
- **Multi** — supports multi-value OR (`/`), AND (`&`), or comparison operators (`>`, `<`, `>=`, `<=`, `=`, `~=`)
- **NP** — minimum Nampower version required
- **Addon** — addon required or recommended

## Player Conditionals (@player)

These always evaluate against the player. Cannot be redirected with `@unit`.

| Conditional | Description | No | Multi | Example | NP | Addon |
|-------------|-------------|:--:|:-----:|---------|:--:|-------|
| `cdgcd` | Spell/item CD remaining (includes GCD) | ✅ | ✅ | `[cdgcd:Sprint>0]` | | |
| `channeled` | Player is channeling | ✅ | ✅ | `[channeled]` `[channeled:Arcane_Missiles]` | | |
| `checkcasting` | True if NOT casting (specific spell) | — | ✅ | `[checkcasting]` `[checkcasting:Frostbolt]` | | |
| `checkchanneled` | True if NOT channeling (specific spell) | — | ✅ | `[checkchanneled]` `[checkchanneled:Evocation]` | | |
| `combat` | In combat (player default, or unit) | ✅ | ✅ | `[combat]` `[combat:target]` | | |
| `combo` | Combo points | ✅ | ✅ | `[combo:>=4]` | | |
| `cooldown` | Spell/item CD remaining (ignores GCD) | ✅ | ✅ | `[cooldown:Sprint<5]` | | |
| `druidmana` | Druid mana while shapeshifted | — | ✅ | `[druidmana:>=500]` | | |
| `equipped` | Item or weapon type equipped | ✅ | ✅ | `[equipped:Daggers/Swords]` | | |
| `form` / `stance` | Shapeshift form or stance index | ✅ | ✅ | `[form:1/3]` `[stance:2]` | | |
| `gcd` | GCD is active / time remaining | ✅ | ✅ | `[gcd]` `[gcd:<1]` | | |
| `group` | Player is in group type | ✅ | ✅ | `[group:party/raid]` | | |
| `hastarget` | Player has a target | — | — | `[hastarget]` | | |
| `inbag` | Item exists in bags (with optional count) | ✅ | ✅ | `[inbag:Hearthstone]` `[noinbag:Soul_Shard]` `[inbag:Soul_Shard<12]` | | |
| `incominghit` | Incoming attack type/timing | ✅ | ✅ | `[incominghit:crushing]` `[noincominghit:crit]` | v2.24 | |
| `keydown` | Key is currently held down | ✅ | ✅ | `[keydown:f]` `[keydown:space/enter]` | v2.41 | |
| `known` | Spell/talent known (with rank) | ✅ | ✅ | `[known:Berserk]` `[known:Frostbolt>#2]` | | |
| `lastcast` | Seconds since last successful cast of spell (or action spell) | ✅ | ✅ | `[lastcast:>60]` `[lastcast:Spirit_Link>60]` `[lc:>60]` | | |
| `lastswing` | Player melee swing type/timing | ✅ | ✅ | `[lastswing:dodge]` `[lastswing:<2]` | v2.24 | |
| `mhimbue` | Main hand has temporary imbue | ✅ | ✅ | `[mhimbue:Instant_Poison<300]` `[mhimbue:>#5]` | | |
| `mod` | Modifier key pressed | ✅ | ✅ | `[mod:alt/ctrl]` | | |
| `moving` | Moving / speed % | ✅ | ✅ | `[moving]` `[moving:>100&<200]` | | MonkeySpeed (speed %) |
| `mydummy` | PartyFollow dummy-place token held | ✅ | — | `[mydummy]` `[nomydummy]` | | PartyFollow |
| `mybuff` | Player has buff (with time/stacks) | ✅ | ✅ | `[mybuff:Thorns<5]` `[nomybuff:MotW/GotW]` | | |
| `mybuffcapped` | Player buff bar full (32) | ✅ | — | `[nomybuffcapped]` | v2.20 | |
| `mybuffcount` | Player buff slot count (32 max) | ✅ | ✅ | `[mybuffcount:>15]` `[nomybuffcount:>28]` | | |
| `mycc` | Player has CC effect | ✅ | ✅ | `[mycc:stun/silence]` `[nomycc]` | | |
| `mydebuff` | Player has debuff (with time/stacks) | ✅ | ✅ | `[mydebuff:Curse_of_Agony]` | | |
| `mydebuffcapped` | Player debuff bar full (16) | ✅ | — | `[nomydebuffcapped]` | v2.20 | |
| `myhp` | Player HP % | — | ✅ | `[myhp:<30]` `[myhp:>20&<50]` | | |
| `myhplost` | Player HP deficit (max - current) | — | ✅ | `[myhplost:>500]` | | |
| `mylevel` | Player level | — | ✅ | `[mylevel:=60]` | | |
| `mypower` | Player mana/rage/energy % | — | ✅ | `[mypower:>50]` | | |
| `mypowerlost` | Player power deficit | — | ✅ | `[mypowerlost:>200]` | | |
| `myrawhp` | Player raw HP value | — | ✅ | `[myrawhp:>1000]` | | |
| `myrawpower` | Player raw power value | — | ✅ | `[myrawpower:>=40]` | | |
| `nextslamclip` / `nonextslamclip` | Instant now will/won't cause next Slam to clip | ✅ | — | `[nonextslamclip]` | | SP_SwingTimer |
| `rangedclip` / `norangedclip` | Hunter: block during Auto Shot aim windup (`GetCurrentCastingInfo`); else cast-time uses SP_SwingTimer remaining≥cast | ✅ | — | `[norangedclip]` | | SuperWoW/Nampower (hunter) / SP_SwingTimer |
| `midshot` / `nomidshot` | Auto Shot aim windup (`GetCurrentCastingInfo` casting=1, id 75) | ✅ | — | `[nomidshot]` | | SuperWoW/Nampower |
| `danger` / `nodanger` | Target NPC casts fear/horror or disarm (DB spell lists / AI). Kind required: `fear`, `disarm` | ✅ | — | `[danger:fear]` `[danger:disarm]` `[danger:fear:focus]` | | SuperWoW `UnitCreatureID` preferred |
| `npcimmune` / `nonpcimmune` | DB static immunities (`disarm`/`fear`/`bleed`/`poison`/`taunt`). Not the same as learned `[immune:]` | ✅ | — | `[npcimmune:bleed]` `[nonpcimmune:taunt]` | | SuperWoW `UnitCreatureID` preferred |
| `rangedtimer` | Ranged swing timer % elapsed | ✅ | ✅ | `[rangedtimer:>80]` | | SP_SwingTimer |
| `notarget` | Player has no target | — | — | `[notarget]` | | |
| `ohimbue` | Off hand has temporary imbue | ✅ | ✅ | `[noohimbue]` `[ohimbue:Crippling_Poison]` | | |
| `onswingpending` | On-swing spell pending | ✅ | — | `[onswingpending]` | v2.12 | |
| `partyhp` | Count of party members matching HP% filter | — | ✅ | `[partyhp:<30>2]` | | |
| `partypower` | Count of party members matching power% filter | — | ✅ | `[partypower:<30>1]` | | |
| `pet` | Has active pet (with family) | ✅ | ✅ | `[pet]` `[pet:Cat/Wolf]` | | |
| `queuedspell` | Spell is queued | ✅ | ✅ | `[queuedspell]` `[queuedspell:Fireball]` | v2.12 | |
| `reactive` | Reactive ability available (on bar) | ✅ | ✅ | `[reactive:Overpower]` | | |
| `resting` | In rest area | ✅ | — | `[resting]` | | |
| `rooted` | Player is rooted | ✅ | — | `[rooted]` `[norooted]` | v2.36 | |
| `rtimer` | Alias for rangedtimer | ✅ | ✅ | `[rtimer:<15]` | | SP_SwingTimer |
| `selfcasting` | Player is casting or channeling | ✅ | ✅ | `[selfcasting]` `[noselfcasting:Hearthstone]` | | |
| `slamclip` / `noslamclip` | Slam now will/won't clip auto-attack | ✅ | — | `[noslamclip]` | | SP_SwingTimer |
| `spellcasttime` | Spell cast time from tooltip (real-time) | ✅ | ✅ | `[spellcasttime:>1.5]` `[spellcasttime:Frostbolt<2]` | | |
| `stat` | Player stat value | ✅ | ✅ | `[stat:agi>100]` `[stat:ap>1000]` | | |
| `stealth` | In stealth (Rogue/Druid) | ✅ | — | `[stealth]` | | |
| `stimer` | Alias for swingtimer | ✅ | ✅ | `[stimer:<15]` | | SP_SwingTimer |
| `swimming` | Swimming (Druid only) | ✅ | — | `[swimming]` | | |
| `swingtimer` | Swing timer % elapsed | ✅ | ✅ | `[swingtimer:>80]` | | SP_SwingTimer |
| `totem` | Active totem by slot/name (ClassicAPI bar) | ✅ | ✅ | `[totem:1/2/3/4]` `[nototem:战栗图腾]` | | ClassicAPI |
| `totemdistance` | Nearest active totem distance (yards) | ✅ | ✅ | `[totemdistance:>30]` | | ClassicAPI |
| `usable` | Spell/item is usable now | ✅ | ✅ | `[usable:Overpower]` | | |
| `zone` | Current zone name | ✅ | ✅ | `[zone:Ironforge/Stormwind]` | | |

## Target Conditionals (default @target)

These default to checking the current target. Most can be redirected with `@unit` (e.g., `[@focus,hp:<30]`, `[@mouseover,exists]`).

| Conditional | Description | No | Multi | Example | NP | Addon |
|-------------|-------------|:--:|:-----:|---------|:--:|-------|
| `alive` | Unit is alive | ✅ | — | `[alive]` | | |
| `behind` | Behind target / count behind | ✅ | ✅ | `[behind]` `[behind:>=2]` `[behind:meleerange>1]` | | UnitXP_SP3 |
| `buff` | Target has buff (with time/stacks/rank) | ✅ | ✅ | `[buff:Shield>#3]` `[nobuff:Renew/Rejuv]` `[buff:Regrowth(Rank_9)]` | | |
| `buffcapped` | Target buff bar full (32) | ✅ | — | `[nobuffcapped]` | v2.20 | |
| `casting` | Target is casting/channeling (specific spell) | ✅ | ✅ | `[casting]` `[casting:Heal]` | | SuperWoW / Nampower |
| `casttime` | Target cast-bar remaining (cast **or** channel, seconds) | ✅ | ✅ | `[casttime:<0.5]` | | SuperWoW / Nampower |
| `cc` | Target has CC effect | ✅ | ✅ | `[cc:stun/fear]` `[nocc:polymorph]` | | |
| `channeltime` | Target **channel** remaining only (seconds) | ✅ | ✅ | `[channeltime:<0.5]` | | SuperWoW / Nampower |
| `class` | Target class (players only) | ✅ | ✅ | `[class:Warrior/Priest]` | | |
| `cursive` | GUID-based debuff tracking (time remaining) | ✅ | ✅ | `[cursive:Rake<3]` `[nocursive:Rip]` | | Cursive |
| `dead` | Unit is dead | ✅ | — | `[dead]` | | |
| `debuff` | Target has debuff (with time/stacks/rank) | ✅ | ✅ | `[debuff:Moonfire<4]` `[nodebuff:Rake]` `[debuff:Moonfire(Rank_10)]` | | |
| `debuffcapped` | Target debuff bar full | ✅ | — | `[nodebuffcapped]` | v2.20 | |
| `distance` | Distance in yards / count within range | ✅ | ✅ | `[distance:<40]` `[distance:30>1]` `[distance:30:facing>1]` | | UnitXP_SP3 |
| `exists` | Unit exists | ✅ | — | `[@mouseover,exists]` | | |
| `facing` | Facing target / count facing | ✅ | ✅ | `[facing]` `[facing:>2]` `[facing:meleerange>1]` | | UnitXP_SP3 |
| `harm` | Unit is hostile | ✅ | — | `[harm]` | | |
| `help` | Unit is friendly | ✅ | — | `[help]` | | |
| `hp` | Target HP % | — | ✅ | `[hp:<20]` `[hp:>30&<70]` | | |
| `hplost` | Target HP deficit (max - current) | — | ✅ | `[hplost:>1000]` | | |
| `immune` | Target is immune (school or CC type) | ✅ | ✅ | `[noimmune:fire]` `[noimmune:stun]` | | |
| `inrange` | In spell range / count in range | ✅ | ✅ | `[inrange:Charge]` `[inrange:Multi-Shot>1]` | | UnitXP_SP3 (count) |
| `insight` | In line of sight / count in LoS | ✅ | ✅ | `[insight]` `[insight:>0]` | | UnitXP_SP3 |
| `isnpc` | Unit is an NPC | ✅ | — | `[isnpc]` | | |
| `isplayer` | Unit is a player | ✅ | — | `[isplayer]` | | |
| `istank` | Unit is marked as tank | ✅ | — | `[istank]` `[@focus,istank]` | | pfUI |
| `level` | Target level (skull = 63) | — | ✅ | `[level:>60]` | | |
| `meleerange` | In melee range / count in melee | ✅ | ✅ | `[meleerange]` `[meleerange:>1]` `[meleerange:facing>1]` | | UnitXP_SP3 |
| `member` | Target is in party or raid | ✅ | — | `[member]` | | |
| `multiscan` | Scan enemies by priority, soft-cast | — | ✅ | `[multiscan:nearest]` `[multiscan:skull]` | | UnitXP_SP3 |
| `mytag` | Target is tapped by you | ✅ | — | `[mytag]` `[nomytag]` | | |
| `name` | Exact name match (case-insensitive) | ✅ | ✅ | `[name:Onyxia]` `[noname:Critter/Dummy]` | | |
| `othertag` | Target is tapped by someone else | ✅ | — | `[othertag]` `[noothertag]` | | |
| `outrange` | Out of spell range / count out | ✅ | ✅ | `[outrange:Charge]` `[outrange:Charge>0]` | | UnitXP_SP3 (count) |
| `party` | Unit is in your party | ✅ | ✅ | `[party]` `[party:focus]` | | |
| `power` | Target mana/rage/energy % | — | ✅ | `[power:<30]` | | |
| `powerlost` | Target power deficit | — | ✅ | `[powerlost:>100]` | | |
| `powertype` | Target power type | ✅ | ✅ | `[powertype:mana/rage]` | | |
| `raid` | Unit is in your raid | ✅ | ✅ | `[raid]` `[raid:mouseover]` | | |
| `rawhp` | Target raw HP value | — | ✅ | `[rawhp:>5000]` | | |
| `rawpower` | Target raw power value | — | ✅ | `[rawpower:>500]` | | |
| `resisted` | Last spell was resisted | ✅ | ✅ | `[resisted]` `[resisted:full/partial]` | | |
| `tag` | Target is tapped by anyone | ✅ | — | `[tag]` `[notag]` | | |
| `targeting` | Unit is targeting you or a tank | ✅ | ✅ | `[targeting:player]` `[notargeting:tank]` | | pfUI (for tank) |
| `threat` | Threat % on target (100 = pull) | ✅ | ✅ | `[threat:>80]` | | TWThreat |
| `tte` | Time to execute threshold (seconds) | ✅ | ✅ | `[tte:<5]` | | TimeToKill |
| `ttk` | Time to kill target (seconds) | ✅ | ✅ | `[ttk:<10]` | | TimeToKill |
| `type` | Creature type | ✅ | ✅ | `[type:Undead/Beast]` | | |

## Extended Unit Tokens (Nampower v2.41+)

With Nampower v2.41+, all `[@unit]` redirects support additional token formats beyond standard tokens:

| Token format | Resolves to | Example |
|---|---|---|
| `mark1`–`mark8` | Unit bearing that raid marker | `[@mark1,harm]` |
| `<base>owner` | Owner/summoner of `<base>` | `[@targetowner,help]` — cast on target's owner |
| `<base>target` | Target of `<base>` | `[@mouseovertarget,hp:<30]` |
| `<base>pet` | Pet of `<base>` | `[@party1pet,exists]` |
| `pettarget` | Your pet's target | `[@pettarget,harm]` |
| `leader` | Party leader | `[@leader,distance:<5]` `[@leader,meleerange]` |
| `leadertarget` | Party leader's target | `[@leadertarget,harm]` `/target [@leadertarget]` |
| `leaderpet` | Party leader's pet | `[@leaderpet,exists]` |
| `leaderpettarget` | Party leader's pet's target | `[@leaderpettarget,harm]` |
| `partylhp` | Party member with lowest HP % (incl. player) | `[@partylhp,help]` |
| `partylrawhp` | Party member with lowest remaining HP (incl. player) | `[@partylrawhp,help]` |

`<base>` can be any standard token (`target`, `mouseover`, `party1`–`party4`, `raid1`–`raid40`…), a GUID string, or a mark token (`mark1`–`mark8`). Suffix matching is case-insensitive.

`leader` / `leadertarget` / `leaderpet` / `leaderpettarget` resolve via `GetPartyLeaderIndex()` to `partyN` / `partyNtarget` / `partypetN` / `partypetNtarget`. They are nil when you are the party leader or not in a party.

`partylhp` / `partylrawhp` scan `player` + `party1`–`partyN` (living, connected, friendly). Nil if no valid ally.

```lua
/cast [@targetowner,help] Rejuvenation      -- Heal the owner of your target (e.g. a pet)
/cast [@mark1target,harm] Polymorph         -- Cast on whatever the skull-marked unit is targeting
/cast [@party1pet,exists] Mend Pet          -- Heal party1's pet if it exists
/cast [@leader,distance:<5] Charge          -- Only if within 5 yards of party leader
/cast [@leader,meleerange] Heroic Strike    -- Only if in melee range of party leader
/target [@leadertarget,exists,harm,nodead]  -- Assist party leader's target
/startattack [@pettarget,exists,harm]       -- Attack what your pet is attacking
/cast [@leaderpettarget,harm] Growl         -- (example) act on leader pet's target
/cast [@partylhp,help,nodead,hp:<60] Flash of Light  -- Lowest HP% ally, only if below 60%
/cast [@partylrawhp,help,nodead] Holy Light           -- Heal lowest raw-HP party member
```

## Party Condition Count (`partyhp` / `partypower`)

Counts living party members (including the player) that match an HP% or power% filter, then compares that count. Syntax is filter operator+amount immediately followed by count operator+amount (similar shape to `distance` count mode).

| Form | Meaning |
|------|---------|
| `partyhp:<30>2` | More than 2 party members below 30% HP |
| `partyhp:>=50>=2` | At least 2 party members at ≥50% HP |
| `partypower:<30>1` | More than 1 party member below 30% power |
| `partyhp:30>2` | Shorthand: same as `partyhp:<30>2` (implicit filter `<`) |

```lua
/cast [partyhp:<80>3] Prayer of Healing          -- AoE heal if 4+ injured
/cast [partyhp:<40>0,@partylhp] Flash Heal       -- Single-target if anyone critical
/cast [partypower:<30>1] Innervate               -- Mana help when 2+ low on power
```

## Multi-Unit Count Mode

Range and position conditionals (`meleerange`, `behind`, `facing`, `insight`, `inrange`, `outrange`, `distance`) support counting enemies when given an operator + number. Requires UnitXP_SP3. Operators: `>`, `<`, `>=`, `<=`, `=`, `~=`

```lua
/cast [meleerange:>1] Whirlwind           -- AoE if 2+ enemies in melee
/cast [behind:>=2] Blade Flurry           -- Cleave if behind 2+ enemies
/cast [facing:>2] Cone of Cold            -- Frontal AoE if facing 3+ enemies
/cast [inrange:Multi-Shot>1] Multi-Shot   -- AoE if 2+ in spell range
/cast [insight:>0] Arcane Explosion       -- AoE if any enemy in LoS
/cast [distance:30>2] Volley              -- AoE if 3+ enemies within 30 yards
```

### Compound Count Mode (Filters)

Count mode conditionals can combine checks using a **filter qualifier** so that each enemy is tested against multiple conditions simultaneously. Without filters, separate conditionals like `[facing:>1 meleerange:>1]` count independently — an enemy could satisfy one check but not the other, giving false positives.

**Syntax:** `[conditional:filter>N]` or `[conditional:distance:filter>N]`

#### Available Filters

| Filter | Effect |
|--------|--------|
| `facing` | Enemy is in front of the player |
| `behind` | Player is behind the enemy |
| `meleerange` | Enemy is in melee range |

#### Conditionals Supporting Filters

| Conditional | Filter syntax | Meaning |
|---|---|---|
| `meleerange` | `[meleerange:facing>N]` | In melee range AND facing |
| `meleerange` | `[meleerange:behind>N]` | In melee range AND behind |
| `nomeleerange` | `[nomeleerange:facing>N]` | NOT in melee range AND facing |
| `facing` | `[facing:meleerange>N]` | Facing AND in melee range |
| `facing` | `[facing:10>N]` | Facing AND within 10 yards |
| `nofacing` | `[nofacing:meleerange>N]` | NOT facing AND in melee range |
| `behind` | `[behind:meleerange>N]` | Behind AND in melee range |
| `behind` | `[behind:10>N]` | Behind AND within 10 yards |
| `nobehind` | `[nobehind:meleerange>N]` | NOT behind AND in melee range |
| `distance` | `[distance:30>N]` | Within 30 yards (count mode, no filter) |
| `distance` | `[distance:30:facing>N]` | Within 30 yards AND facing |
| `distance` | `[distance:30:behind>N]` | Within 30 yards AND behind |
| `nodistance` | `[nodistance:30:facing>N]` | NOT within 30 yards AND facing |

For `facing`, `nofacing`, `behind`, and `nobehind`, a number as the filter name sets a distance threshold (in yards) instead of a named filter.

For `distance` and `nodistance`, the distance threshold and filter are separated by a colon: `distance:YARDS:FILTER>COUNT`.

#### Examples

```lua
-- Cleave only if 2+ enemies in melee range AND in front of you
/cast [meleerange:facing>1] Cleave

-- Cancel Blade Flurry if fewer than 2 enemies within 10 yards
/cancelaura [distance:10<2] Blade Flurry

-- AoE if 3+ enemies within 30 yards and facing
/cast [distance:30:facing>2] Cone of Cold

-- Whirlwind if 2+ enemies in melee, even those behind you
/cast [meleerange:>1] Whirlwind

-- Only Backstab if behind 1+ enemy in melee range
/cast [behind:meleerange>0] Backstab
```

## Cast / Channel Timing (`casting`, `casttime`, `channeltime`)

These are **target** conditionals (default `@target`). They work with `[@unit]` redirects and with `[multiscan:…]` soft-targets (GUID).

| Conditional | Checks | When unit is not casting |
|-------------|--------|--------------------------|
| `casting` / `nocasting` | Unit has an active cast or channel (optional spell name) | `casting` → false |
| `casttime` / `nocasttime` | Remaining time on the cast bar (normal cast **or** channel) | `casttime` → false (not treated as `0`) |
| `channeltime` / `nochanneltime` | Remaining time on a **channel** only | `channeltime` → false |

**Requirements:** SuperWoW (`UNIT_CASTEVENT`) and/or Nampower (`SPELL_START_SELF` / `SPELL_START_OTHER`). Without cast events for other units, only the player's own bar is reliable.

**Do not confuse with player-only conditionals:**

| Conditional | Scope |
|-------------|--------|
| `selfcasting` / `channeled` | Player's own cast/channel state |
| `spellcasttime` | Tooltip cast time of a **spell** (e.g. is Frostbolt > 1.5s), not a unit's remaining bar |
| `lastcast` / `lc` | Seconds since **your** last successful cast of a spell (ICD-style gate) |

**Interrupt example** (Earth Shock when a nearby enemy's cast/channel finishes in under 1s):

```lua
/cast [multiscan:nearest,harm,casting,casttime:<1,nocooldown] Earth Shock
```

- Prefer pairing `casting` with `casttime:<N` so the line only matches units that are actually casting.
- `casttime` includes channels (good for interrupts). Use `channeltime` when you specifically need channels only.
- Negation: `[nocasttime:<0.5]` is true when the unit is **not** casting, or remaining time is **≥ 0.5s**.

## Last Cast Gate (`lastcast` / `lc`)

Throttle how often you re-cast a spell, independent of its real cooldown. Tracks successful player casts via Nampower `SPELL_CAST_EVENT` and/or SuperWoW `UNIT_CASTEVENT`.

| Form | Meaning |
|------|---------|
| `[lastcast:>60]` / `[lc:>60]` | Action spell was last cast **more than** 60s ago (or never) |
| `[lastcast:Spirit_Link>60]` | Named spell elapsed > 60s |
| `[lastcast:spell:45500>60]` | Same, by spell ID |
| `[nolastcast:>60]` | Negation — cast was within the last 60s |

Never-cast is treated as infinite elapsed, so `[lastcast:>60]` passes until the first successful cast.

```lua
/cast [nocd,@leader,lc:>60] 灵魂链接
```

## Multiscan (Target Scanning)

Scans enemies and soft-casts without changing your target. Requires UnitXP_SP3. Scanned targets must be in combat with player (exceptions: current target and `@unit` specified in macro).

| Priority | Description |
|----------|-------------|
| `nearest` | Closest enemy |
| `farthest` | Farthest enemy |
| `highesthp` / `lowesthp` | Highest/lowest HP % |
| `highestrawhp` / `lowestrawhp` | Highest/lowest raw HP |
| `markorder` | First mark in kill order (skull→cross→square→moon→triangle→diamond→circle→star) |
| `skull` `cross` `square` `moon` `triangle` `diamond` `circle` `star` | Specific raid mark |

```lua
/cast [multiscan:nearest,nodebuff:Rake] Rake
/cast [multiscan:skull,harm] Eviscerate
/cast [multiscan:nearest,notargeting:tank,harm] Taunt
/cast [multiscan:nearest,harm,casting,casttime:<1] Earth Shock   -- interrupt near cast finish
```

## Modifiers

Modifiers are special keywords used inside `[...]` that change how the action is performed rather than gating execution. They are evaluated after the spell is cast or item is used.

| Modifier | Description | Example |
|----------|-------------|---------|
| `mouseuse` | Auto-clicks the AOE targeting circle at the current cursor position | `/cast [mouseuse] Flamestrike` |

### mouseuse

When a spell or item brings up the ground-targeting circle (e.g., Flamestrike, Blizzard, Stratholme Holy Water), `[mouseuse]` automatically places it at the mouse cursor position. If the spell fails to cast (cooldown, missing item, etc.), no click occurs.

```lua
/cast [mouseuse] Flamestrike                           -- Cast Flamestrike at cursor
/use [mouseuse] Stratholme Holy Water                  -- Use Holy Water at cursor
/cast [mouseuse,mod:shift] Blizzard; Frostbolt         -- Shift: Blizzard at cursor, otherwise Frostbolt
```
