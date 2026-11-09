# Darklord Class Guide

**Versions:** every feature is tagged with the first game version it shipped in. *0.3.6+* means it was already in 0.3.6 or earlier.

The Darklord is a chaos-aligned dark spellcaster who bends demons and beasts to their will. Alongside a small kit of control and self-sustain abilities, the Darklord's signature is **summoning**: conjuring creatures that fight at your side.

---

## Level Features

Automatically granted at the listed level.

| Level | Feature | Notes | Since |
|-------|---------|-------|-------|
| 1 | Absorb Pain | Self-sustain / damage mitigation. | 0.4+ |
| 2 | Seduce, Command | Control abilities: Seduce stuns a target that fails a Wisdom save, and costs **Chaos**, not Lust *(0.6.6+; a Succubus/Dark Lord keeps the Lust version)*. Command is a debuff. | 0.4+ |
| 5 | Extra Attack | An additional attack action per turn. | 0.4+ |
| — | Chaos Rage | Granted only when multiclassed with Barbarian. | 0.4+ |

---

## Spell Options (Level Choices)

Chosen on level up and added to your action list.

| Icon | Ability | Level | Energy | Description | Since |
|------|---------|-------|--------|-------------|-------|
| ![](assets/heat_icon.webp) | Heat | 2 | 2 | Kindles magical warmth in a target. Constitution save or become **Hot**: 1d5 heat damage/turn for 5 turns. | 0.4+ |
| ![](assets/black_hole_icon.webp) | Black Hole | 14 | — | Tri-affinity capstone (requires all three affinities). 5 x 5 blast that drags enemies to its centre and halves their movement for 3 turns (0.6.3+). | 0.4+ |

---

## Summoning

Summons conjure a creature onto **your** side of the battle. The creature is
**player-controlled** — you pick its action each turn, like a temporary party
member — and it fights until it is slain or the battle ends. **One summon of
each kind can be active at a time** (since 0.6.5): a Raven, a Lesser Demon and
a Demon Elite can all fight together, and casting a kind again dissolves only
the earlier one of that kind.

On the battle grid a summon appears **beside the Darklord on the side facing
the enemy**, so it can act in the fight on its very first turn.

Each tier meaningfully out-scales the last, and every creature's hit points and
damage scale with the Darklord's level.

| Icon | Summon | Level | Energy | Creature | Attacks | Since |
|------|--------|-------|--------|----------|---------|-------|
| ![](assets/summon_raven_icon.webp) | Summon Raven | 2 | 4 | **Raven** — fragile, fast familiar (high initiative, low HP). | Raking Peck (1d4 physical). | 0.4+ |
| ![](assets/summon_lesser_demon_icon.webp) | Summon Lesser Demon | 5 | 8 | **Lesser Demon** — a clawed melee brute. | Demonic Claws (1d8 physical). | 0.4+ |
| ![](assets/summon_demon_elite_icon.webp) | Summon Demon Elite | 9 | 12 | **Demon Elite** — durable and versatile. | Savage Rend (2d6 physical) + Infernal Bolt (2d6 heat). | 0.4+ |
| ![](assets/summon_behemoth_icon.webp) | Summon Behemoth | 13 | 18 | **Behemoth** — enormous HP, a slow wall of muscle. | Crushing Slam (2d10 physical). | 0.4+ |
| ![](assets/summon_hellhound_icon.webp) | Summon Hellhound | 13 | 16 | **Hellhound** — the fire-specialist capstone. | Searing Bite (2d8 heat) + Hellfire Breath (2d6 heat, applies **Hot**). | 0.4+ |

*(0.6.6+)* Summons cost about two-thirds of your Chaos at the level they unlock, so early on a summon is the plan for the fight; they get relatively cheaper as you level. Your **Intelligence modifier** is added to each summon's max HP (once) and to the damage of every hit it lands.

On the battle grid the **Demon Elite**, **Behemoth** and **Hellhound** move
**2 extra squares** a turn (0.6.7+): with one action a turn they could not keep up on the
large late-game grids. The Raven and the Lesser Demon move as usual.

The two level-13 summons are parallel picks: choose the **Behemoth** for a
physical bruiser, or the **Hellhound** for a fire build (its Hellfire Breath
leaves enemies burning with the Hot condition).

### Notes

- Summons are **combat-scoped**: they never join your permanent party and do
  not persist between fights.
- All summon abilities cost **Chaos** energy.
- Natural attacks add the creature's Strength modifier and double their dice on
  a critical hit, just like a weapon strike.

---

## Tips

- **Front-load your summons.** Because each fights until it dies, casting them
  early maximizes the number of turns they act. Every kind you have learned can
  be on the field at once, so a high-level Darklord can field a small army of
  bodies soaking hits and dealing damage every round.
- **The Hellhound pairs with heat synergies.** Its Hot condition stacks
  chip damage on top of other fire effects.
- **The Behemoth is a bodyguard.** Its huge HP pool draws enemy attacks away
  from your squishier party members.
