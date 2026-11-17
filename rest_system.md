# Rest & Camp System

The rest system in Legacy of the Fallen provides two types of recovery: **full rest** (complete recovery) and **camp rest** (scaled recovery based on food).

---

## Full Rest

A full rest completely restores all resources and clears all temporary effects.

### Effects of Full Rest:
- **HP:** Fully restored to max HP
- **Energy:** All energy types (Lust, Chaos, Heavenfire) fully restored to maximum
- **Conditions:** All transient conditions removed (buffs and debuffs)
- **Temporary HP:** Removed
- **Available Actions:** Reset (abilities with "once per rest" become usable again)

### When to Use:
Full rest is used after combat or in safe locations where complete recovery is available. It's the baseline recovery for the game.

```
character.rest()  # Triggers a full rest
```

### Permanent conditions *(0.6.3+)*

A few conditions never clear on rest. Two of them change what a rest can restore:

- **Fragarach Wound** blocks all healing, so a rest restores energy but no HP. It is lifted in Chapter 4, when the Tongs of the First Fire draw the hammer's splinter out of Kallirhoe; from then on she heals and rests normally.
- **Grey Scar** lowers maximum HP by 10% for good. Kallirhoe keeps it if nobody can close her wound properly after the drawing. Rests and heals fill her to the lowered maximum.

---

## Camp Rest

Camp rest is a partial recovery system that scales based on available food. It allows gradual resource recovery during exploration or in dangerous areas where full rest isn't possible.

### How Camp Rest Works:

Camp rest restores resources based on a **calorie ratio** (0.0 to 1.0), where 1.0 represents 1000 kcal of food:

- **Calorie Ratio 0.0** (no food): Conditions/actions reset and HP fully restored; no energy recovery
- **Calorie Ratio 1.0** (full meal): Maximum recovery (100% HP; energy per type: 75% on Medium, 50% on Hard)
- **Values in between** (0.0–1.0): HP always fully restored; energy scaled by ratio

On **Easy** difficulty, all energy types are fully restored regardless of food ratio.

**Heavenfire choices also restore heavenfire.** Every story choice that gives Chrys a Heavenfire
affinity point fully restores heavenfire energy for Chrys and every party member with a heavenfire
pool, outside any rest (`restore_party_heavenfire()` in `affinity_notifications.rpy`).

### Recovery Formula:

| Resource | Maximum Restore | Calculation |
|----------|-----------------|-------------|
| HP | 100% of max | `max_hp` (always full) |
| Lust Energy | Easy: 100%, Medium: 75%, Hard: 50% | `old + (max × pct × ratio)` |
| Chaos Energy | Easy: 100%, Medium: 75%, Hard: 50% | `old + (max × pct × ratio)` |
| Heavenfire Energy | Easy: 100%, Medium: 75%, Hard: 50% | `old + (max × pct × ratio)` |

### Always Restored:
- All transient conditions cleared
- Temporary HP removed
- Available actions reset (once-per-rest abilities become usable)

### When to Use:
Camp rest is used during exploration, when resting in camps, or when you need partial recovery without a full safe rest.

```python
character.rest_at_camp(calorie_ratio)  # 0.0 = no food, 1.0 = full meal
```

### Examples:

**No food (0.0):**
```
character.rest_at_camp(0.0)
# Output: Rests at camp (0% ration): +0 HP restored.
# Conditions cleared, actions reset, but no resource recovery.
```

**Half ration (0.5):**
```
character.rest_at_camp(0.5)
# Output: Rests at camp (50% ration): +X HP restored.
# HP always fully restored; energy scales: 37.5% (Medium) / 25% (Hard) of each energy type.
```

**Full meal (1.0):**
```
character.rest_at_camp(1.0)
# Output: Rests at camp (100% ration): +X HP restored.
# Maximum recovery: 100% HP, 75% (Medium) / 50% (Hard) of each energy type.
```

---

## Rest Mechanics in Combat

After leveling up, your character must call `rest()` to recalculate derived stats:
- Hit points (HP)
- Energy pools

Failing to rest after a level-up will result in stale stat calculations. Always rest after leveling!

```python
character.level_up()
character.rest()  # Recalculate HP and energy
```

---

## Summary

| Type | Usage | HP Restore | Energy Restore | Clears Conditions |
|------|-------|-----------|----------------|--------------------|
| **Full Rest** | Safe location | 100% | 100% | ✓ |
| **Camp Rest** | Exploration | 100% | 0–25% each | ✓ |

Choose the right rest type based on your situation: use full rest in safe zones and camp rest with food during exploration for resource management and risk/reward gameplay.
