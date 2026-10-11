# Reference Tables

## CC Types

For use with `[cc]`, `[mycc]`, `[immune]` conditionals.

| Type | Examples |
|------|----------|
| `stun` | Cheap Shot, Kidney Shot, HoJ, Bash, Gouge, Sap |
| `fear` | Fear, Psychic Scream, Howl of Terror |
| `root` | Entangling Roots, Frost Nova |
| `snare` / `slow` | Hamstring, Wing Clip, Crippling Poison |
| `sleep` | Hibernate, Wyvern Sting |
| `charm` | Mind Control, Seduction |
| `polymorph` | Polymorph (all variants) |
| `banish` | Banish |
| `horror` | Death Coil, Intimidating Shout |
| `disorient` | Scatter Shot, Blind |
| `silence` | Silence, Counterspell |
| `disarm` | Disarm |
| `daze` | Daze effects |
| `freeze` | Freeze effects |
| `shackle` | Shackle Undead |

**Loss-of-control** (checked by bare `[cc]`): stun, fear, sleep, charm, polymorph, banish, horror, freeze, disorient, shackle

## Damage Schools

For use with `[immune]` conditional.

`physical`, `fire`, `frost`, `nature`, `shadow`, `arcane`, `holy`, `bleed`

## Swing/Hit Types

For use with `[lastswing]` and `[incominghit]` conditionals.

| Type | Description |
|------|-------------|
| `crit` | Critical hit |
| `glancing` | Glancing blow |
| `crushing` | Crushing blow (incoming only) |
| `miss` | Attack missed |
| `dodge` / `dodged` | Target dodged |
| `parry` / `parried` | Target parried |
| `blocked` / `block` | Attack was blocked |
| `offhand` / `oh` | Off-hand swing (lastswing only) |
| `mainhand` / `mh` | Main-hand swing (lastswing only) |
| `hit` | Successful hit (not miss/dodge/parry) |

## Stat Types

For use with `[stat]` conditional.

| Category | Types |
|----------|-------|
| Base stats | `str`, `agi`, `stam`, `int`, `spi` |
| Attack power | `ap`, `rap` |
| Spell power | `healing`, `spell_power` (highest across all schools), `arcane_power`, `fire_power`, `frost_power`, `nature_power`, `shadow_power` |
| Defense | `armor`, `defense` |
| Resistances | `arcane_res`, `fire_res`, `frost_res`, `nature_res`, `shadow_res` |

## Aura Capacity

Player: 32 buffs, 16 debuffs. NPCs: 16 debuff slots + 32 overflow = 48 total.

## Speed Reference

For use with `[moving:>N]` (requires MonkeySpeed for exact speed values):

| Value | Meaning |
|-------|---------|
| `0` | Standing still |
| `100` | Normal run speed |
| `160` | Regular mount |
| `200` | Epic mount |
