# Battle Grid

From 0.6, fights play out on an **isometric grid** over the battle map, with every combatant standing on a square as a chibi token. Initiative still sets the turn order; the grid decides who can reach whom.

## Grid size

The grid grows with the fight, using the smallest size that leaves room to move (each side deploys in two columns, and the field allows about five squares per combatant):

| Grid | Columns x rows |
|------|----------------|
| Small | 8 x 5 |
| Medium | 10 x 6 |
| Large | 12 x 7 |
| Largest | 14 x 8 |

## Movement

Each turn a character can move **1 + (DEX − 10) ÷ 4** squares (rounded down), **at least 2**, in any of the 8 directions, never through an occupied square:

| Dexterity | Squares per turn |
|-----------|------------------|
| up to 17 | 2 |
| 18–21 | 3 |
| 22+ | 4 |

Some effects add bonus movement on top: the **Mobile** feat gives +1 square *(0.6.6+)*, and a few bosses are Fleet-Footed.

Movement is really a budget of points: a step costs 1, or 2 into **frozen ground** (see Tile conditions). The blue squares always show where your remaining points can take you.

### Dash *(0.6.1+)*

**Dash** is on every character's action bar during grid fights. It costs no energy and uses one of your actions for the turn. In exchange you get your full move again on top of whatever you have left, so a turn's movement doubles. Squares you walked before dashing still count.

- If Dash was your last action, you then walk the extra squares (blue) and press **End Turn** when you're done.
- With actions left, the turn carries on as normal, and the move hint shows the new total.
- It isn't a disengage. Breaking away from an enemy still draws its free attack.
- A Netted or Pinned character can't dash.
- Enemies (and allies on Auto Battle) dash only when nothing they have can reach anyone this turn, the extra squares get them closer, and they haven't moved yet.

### Knock-back *(0.6.1+)*

Some attacks **push** the target straight away from the attacker: the fighter's **Pushing Shot** (one square on a failed Strength save) and the **Windforce** bow (one square on every hit, two with Pushing Shot).

- The push goes in the 8-way direction closest to a straight line from attacker to target.
- It stops at the edge of the field or at an occupied square, and nobody is hurt by the stop.
- Being pushed is forced movement: it draws **no free attacks** and doesn't use the target's move.
- Netted or Pinned targets are held in place and can't be pushed.
- The combat log says how far ("pushed back 1 square") or that the target held its ground, and the token slides to its new square on the map.

### Drop edges *(0.6.3+)*

A few battle maps have a real drop painted along one edge of the floor. The first is the Chapter 4 Throne terrace, whose cliff over the Deep runs along the **last column**, behind the enemies' starting squares. Every other map's edges stay solid.

- A push or drag carried past a drop edge sends the target **Over the Edge**: off the board onto the rock shelf below for one turn. Nobody can reach them and they take no action.
- At the start of the turn after, they climb back up on the free square along that edge nearest where they went over, and the climb costs **1d6**.
- It works for both sides. The party can shove the host over, and a party member who has got round onto the cliff side can be shoved over in turn.
- Poseidon's **The Sea Stands Up** drags everyone in its band who fails a Dexterity save **two squares toward the cliff**, and over it from the last squares. His **Trident Sweep** shoves foes two squares straight away from him on a failed Strength save.
- Off the grid (classic layout) there is no edge. The sea takes someone over only when they fail its save by 5 or more.

## Tile conditions *(0.6.3+)*

Squares can carry conditions of their own, shown on the map. They last a number of rounds, count down at the start of each of their caster's turns (so everyone gets that many turns with them), and are gone when the fight ends. They are saved with the game mid-fight.

### Frozen ground

**Sleet Storm** freezes every square of its 5 x 5, empty ones too, for **3 rounds**. Frozen squares are drawn pale icy blue with a frosty rim and cracks. Casting it again over frozen squares refreshes them to 3 rounds (with the new cast's DC).

- **Half movement:** each step *into* a frozen square costs 2 movement points. A 2-square character can make one icy step a turn; Dash still adds a full move.
- **Slipping:** the first frozen square anyone walks onto during a move (allies and enemies alike) calls for a **Dexterity save** against the caster's spell save DC. On a failure they stop on that square, fall **Prone** (every attack against them is a critical hit until the start of their next turn, and getting up costs 1 square of that turn's movement) and **their turn ends**: no more moves or actions. One save per move; a later move that turn rolls again.
- Being **pushed or pulled** onto ice (knock-back, Black Hole) never makes you slip, and neither does standing on it.
- Sleet Storm no longer puts the **Icy** condition on anyone *(0.6.7+)*: the frozen squares do the slipping. **Blizzard** freezes meltwater squares in its 3x3 back into ice, at its own DC *(0.6.7+)*.
- Enemies (and allies on Auto Battle) count the doubled cost, walk round ice when that costs them nothing extra, and only cross it when it buys them something.
- **Fliers ignore tile conditions** *(0.6.6+)*: Pegasus, the Dark Lord's Summoned Raven, the Olympian War Angels and the Furies (Alecto, Megaera, Tisiphone and their fury girls) pay normal cost on frozen ground, never slip, and are never soaked by wet ground.
- Off the grid (classic layout) nothing freezes.

## Reach

- **Melee** attacks reach the 8 squares around you (reach 1).
- **Touch spells and weapon-delivered spells** are reach 1 too: Heal, Greater Heal, Lay on Hands, Divine Bitch Slap and the smites (Divine Smite, Water Smite and the like).
- **Ranged weapons** have a range *(0.6.10+)*. Equipping a bow or firearm turns your basic attack into a ranged attack. Squares are counted like a king's moves, so diagonals count as 1:

  | Weapon | Normal | Disadvantage | Out of range |
  |---|---|---|---|
  | Rifles and bows | 1-7 | 8-9 | 10+ |
  | AR-15 and Euryale's Rifle | 1-8 | 9-10 | 11+ |
  | Revolvers, crossbows, the Olympian Javelin, the Whaling Gun | 1-5 | 6-9 | 10+ |

  Ranged actions that don't fire your weapon, such as a thrown net or an elf-shot, use the rifle band.
- **Spells** reach 9 squares, with no long-range penalty. An aimed area spell must land within 9 squares of the caster.
- **Close-in weapon moves need a melee weapon** *(0.6.1+)*: the fighter's maneuvers, the smites, Heavenfire Blade, Glacial Strike and Reckless Attack are greyed out while a bow or firearm is equipped. Execute Strike and Sneak Attack follow the weapon instead and shoot with a bow or gun.
- A few breath attacks reach 2 squares.

## Engagement

- **Leaving** a square next to an enemy gives that enemy one free melee attack against you (once per enemy per move).
- **Stepping up** next to an enemy is free, unless that enemy has **Sentinel** (a free attack, and a hit stops your move there) or **Feral Initiative** (a free attack that doesn't stop you) *(0.6.2+)*.
- Each character gets one free attack (reaction) per round.
- A **ranged or spell attack** made while an enemy stands next to you rolls with **disadvantage**.
- A **weapon shot past its normal range** also rolls with disadvantage (see Reach).

## Area spells

Area spells hit a square area centred on the square you aim at; a few are centred on the caster instead.

**Friendly fire** *(0.6.5+)*: a damaging blast hits **everyone** standing in its area, friend or foe. An aimed blast that covers your own square hits you too; one centred on the caster (Heavenfire Nova, Forge Flame, Earthshaker) never hurts the caster. This covers Fireball, Blizzard, Sand Storm, Lightning Storm, Divine Wrath, Black Hole, Heavenfire Nova, Devouring Maw, Spore Cloud, River Surge, the fighter's Volley and Suppressing Fire, and the boss blasts. Melee sweeps (Cleave, Leg Sweep, Trident Sweep), Chain Lightning, Semi-Automatic Shot, and blasts that only apply a condition (Sleet Storm, Web Barrage) still hit only enemies. AI casters aim to keep their own side out of a blast, and will not cast one that catches as many friends as foes.

| Spell | Area |
|-------|------|
| Fireball | 2 x 2 |
| Web Barrage, Spore Cloud, Blizzard, Sand Storm | 3 x 3 |
| Sleet Storm, Divine Wrath | 5 x 5 (Sleet Storm also freezes it, see Tile conditions) |
| Black Hole | 5 x 5; drags everyone caught to the centre and halves their movement for 3 turns *(0.6.3+)* |
| Heavenfire Nova | 5 x 5 around the caster |
| Leg Sweep (Fighter) | 3 x 3 around the caster |
| Cleave (Fighter) | a line of 3 squares in front of or behind the caster |
| River Surge (Kallirhoe) | a line 1 column wide and 4 rows tall, aimed anywhere *(0.6.1+)* |
| Semi-Automatic Shot (AR15, Euryale's rifle) | not an area since 0.6.5: pick up to **6 enemies** one by one, then Fire (the AI takes its target plus the nearest others); allies are never hit |
| Volley, Suppressing Fire (Fighter) | 3 x 3, aimed anywhere in range *(0.6.1+)* |
| Trident Sweep (Poseidon) | a line of 3 squares in front of or behind him *(0.6.3+)* |
| The Sea Stands Up (Poseidon) | a band 3 columns wide and the full depth of the field, aimed anywhere; then not again for two of his turns *(0.6.3+)* |
| Earthshaker (Poseidon) | 5 x 5 around him; Prone on a failed Dexterity save, twice per battle *(0.6.3+)* |

Exact values live in `combat_attacks.py`, `cold_movesets.py` and `poseidon_movesets.py` (`splash_size`, `splash_dims`, `splash_self`, `reach`). Drop edges are `combat_grid.EDGE_MAPS`. Tile conditions are `combat_grid.TileEffect` / `FrozenTile` (`tile_effects` on the grid).
