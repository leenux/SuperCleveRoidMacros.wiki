# Immunity Tracking

Auto-learns NPC immunities from combat. When a spell fails with "immune", the addon remembers it for that NPC.

For **pre-built DB lists** (creature ID), use `[npcimmune:bleed|disarm|fear|poison|taunt]` / `[danger:fear|disarm]` instead — see [Features](Features) and [Conditionals](Conditionals). Those do not replace learned `[immune:]`.

## Using `[noimmune]`

| Usage | What it checks |
|-------|----------------|
| `[noimmune]` | Auto-detects spell's school from action |
| `[noimmune:fire]` | Fire immunity specifically |
| `[noimmune:bleed]` | Bleed immunity specifically |
| `[noimmune:stun]` | Stun CC immunity |

**Split damage spells** (Rake, Pounce, Garrote) have initial physical hit + bleed DoT. `[noimmune]` automatically checks **both** components.

```lua
/cast [noimmune] Rake                    -- Checks physical AND bleed
/cast [noimmune:stun] Cheap Shot         -- Checks stun immunity
/cast [noimmune:shadow] Corruption       -- Checks shadow immunity
```

## Manual Immunity Commands

```lua
/cleveroid addimmune "Boss Name" bleed          -- Permanent immunity
/cleveroid addimmune "Boss Name" fire "Shield"  -- Conditional (while buffed)
/cleveroid addccimmune "Boss Name" stun         -- CC immunity
/cleveroid listimmune [school]                  -- View school immunities
/cleveroid listccimmune [type]                  -- View CC immunities
/cleveroid clearccimmune [type]                 -- Clear CC immunities
/cleveroid removeccimmune "Boss Name" type      -- Remove specific CC immunity
```
