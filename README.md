# Legacy of the Fallen

A dark fantasy RPG set in the late 19th century — where Victorian-era society hides a world of fallen angels, demonic powers, and ancient magic. Navigate a story of alliances and corruption, building your character through combat and affinity.

## Combat & Affinities

Characters draw power from three affinities that shape their abilities and unlock class-specific options:

- **Heavenfire** — divine radiance, healing, and sacred destruction
- **Chaos** — the dark affinity of demons; dominion over others, inflicting pain, and bending weaker minds to your will
- **Lust** — seductive power, mind control, and cold domination

Your chosen affinity determines which spells and abilities are available as you level up.

---

## Class Guides

- [Barbarian](barbarian.md) — Rage-fueled melee fighter with Storm Herald elemental abilities
- [Cleric](cleric.md) — Divine healer and radiation damage caster scaled on Wisdom
- [HolyKnight](holyknight.md) — Heavenfire affinity class: Charisma martial that calls judgement, burns with holy fire, turns the undead and shields allies
- [Darklord](darklord.md) — Chaos-aligned dark caster whose signature is summoning demons and beasts to fight beside you
- [Fighter](fighter.md) — Martial master with superior action economy and no resource limits
- [Paladin](paladin.md) — Holy warrior combining divine smites and protecting auras scaled on Charisma
- [Rogue](rogue.md) — Lethal assassin with sneak attacks and shadow abilities scaled on Dexterity
- [Sorcerer](sorcerer.md) — Innate Charisma-based spellcaster with affinity infusions and metamagic
- [Succubus](succubus.md) — Lust-aligned controller who stuns, distracts and vanishes, with cold spells for damage; scaled on Charisma

## Game Systems

- [Battle Grid](grid_combat.md) — Isometric grid combat: movement, reach, engagement and area spells
- [Rest & Camp](rest_system.md) — Rest mechanics and food-based camp recovery
- [Food & Consumables](food.md) — Consumable items and their effects
- [LLM Combat AI](llm_combat_ai.md) — Let a language model run combat decisions, including our free trained combat models on Hugging Face ([bf16](https://huggingface.co/deepglugs/lotf-combat-qwen3.5-4b), [NVFP4](https://huggingface.co/deepglugs/lotf-combat-qwen3.5-4b-nvfp4))

## Extending the Game

- [Modding Guide](modding.md) — Add custom items, enemies, and areas via `game/mods/` without editing core files. Also documents the published [character art models](https://huggingface.co/deepglugs/lotf-models) and their prompt triggers.
- [Content & Shipping](modding_content_and_shipping.md) — Wardrobe outfit mods, asset-production pitfalls, and packaging a mod for distribution
- [ComfyUI Workflows](workflows/) — Ready-to-run pipelines for generating art that matches the game
- [Two-Character CGs & Animation](two_character_cg_pipeline.md) — Qwen compose, one-side-at-a-time genital inpaints, refine, and chained H3 clips (full model + PLORA) for two-figure explicit scenes
- [Outfit Striptease Clips](outfit_striptease.md) — H3 striptease videos driven by an outfit's own pose art
- [Three-Stage Animations](three_stage_animation.md) — The intro → loop → climax clip pattern: which stills anchor each clip, which loop, `assets_gen.yml` entries and scene wiring
- [Camp Masturbation CGs & Videos](camp_masturbate_pipeline.md) — Qwen stills with hand-fixed anatomy (qwen_penis_edit_v1), and full-body H3 masturbation-loop + climax videos for the camp Masturbate action
