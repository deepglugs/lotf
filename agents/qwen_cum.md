# Semen that reads as real — Qwen keep-image edits

How to add a facial / cum to a finished Qwen CG without it coming out as white
latex. Validated on the Succubus Matron defeat-CG matrix, 2026-11-05; the user
picked variant **A** after five rejected rounds.

## The one thing that matters

**Describe the MATERIAL, not the VOLUME.**

Volume words — *thick ropes*, *heavy*, *several thick glossy ropes*, *pools*,
*covered* — are what make Qwen paint an opaque white mask over the face. Every
round that led with volume was rejected ("the cum doesn't look real", "still
not realistic cum", "very not realistic"), regardless of how many ropes were
asked for, how the ropes were distributed, or how loudly the prompt said
"NOT a solid white mask". Turning the volume down did not fix it either: three
thin strands still read as latex, just less of it.

The fix is to stop describing *how much* and describe *what it is made of*.
This clause is the recipe:

```
The semen looks REAL: a thin translucent fluid, mostly clear and only faintly
off-white, the consistency of raw egg white - runny, dripping, beading and
pooling in thin wet films that let the skin colour show straight through them,
with sharp specular highlights where the firelight catches the wet surface. It
is NOT opaque white paint, NOT thick latex, NOT a solid matte mask; it is a wet
transparent sheen with a few heavier milky threads in it.
```

The load-bearing parts, in rough order of importance:

1. **`translucent` / `mostly clear` / `let the skin colour show straight
   through`** — the single biggest lever. Opacity is the defect; name it away.
2. **`the consistency of raw egg white`** — a concrete real-world referent
   beats any adjective.
3. **`runny, dripping, beading and pooling in thin wet films`** — motion and
   thinness, not mass.
4. **`sharp specular highlights where the <light source> catches the wet
   surface`** — name the scene's own light source so the wetness is lit
   consistently with the frame.
5. **`a few heavier milky threads in it`** — keeps some opaque accents so it
   still reads as semen rather than water. Put the volume here, in a
   subordinate clause, and nowhere else.
6. The three explicit negations at the end still earn their place, but only
   *alongside* the positive material description — on their own they do
   nothing.

Coverage then takes care of itself; you no longer need "covers at most a third
of her face" or "her eyes, nose and mouth stay uncovered". Those clauses were
in the rejected rounds and did not help.

## Full prompt shape

```
Keep image 1 exactly as it is: the same two people, the same faces, the same
skin tones, the same body markings and jewellery, the same bodies, poses and
hands, the same camera and framing, the same background and lighting. Change
only one thing: the kneeling <explicit identifier>'s face and chest are wet
with semen - several runny translucent threads over <her/his> forehead, cheeks,
lips and chin, dripping from <her/his> jaw down <her/his> throat and onto
<her/his> breasts/chest. <MATERIAL CLAUSE ABOVE> <Her/His> mouth stays open and
<her/his> eyes stay shut.
 <lora:Qwen/qwen21_nsfw_alpacas_v2.safetensors:0.8>
```

Run it as a normal keep-image edit:

```bash
uv run tools/gin.py "$D/de_<slot>.txt" --provider qwen --image "$D/r_<slot>.webp" \
  --size 2560x1088 --qwen-resolution 1664 --seed <seed> \
  --url http://192.168.69.44:<port> --output "$D/<out>.webp"
```

## The LoRA

`<lora:Qwen/qwen21_nsfw_alpacas_v2.safetensors:0.8>` (civitai 2958918, "NSFW
LORA | Qwen Image 2.1") is in the approved variant, but an A/B against plain
Qwen with the same material wording came out near-identical and the user chose
the LoRA side. Treat it as a small bonus, not the cause — **the wording is the
fix**. Keep it on for consistency with the shipped Matron CGs.

**There is no cumshot/facial LoRA for Qwen 2.1 or Flux.2 on civitai.red**
(checked 2026-11-05: every Qwen 2.1 LoRA listed by downloads, plus name/tag/
description searches across Illustrious, Pony and Flux.2). The nearest misses:
`2999120` Qwen-Image-2.1 Uncensored Omni, `1699809` Translucent Milky Slime
SED3 (Illustrious), `905679` Slimy / Fluid / Wet control (Pony). We own
`Flux/Facial_Cumshots_For_Flux.safetensors` but it is Flux.1 — wrong base. If
this ever needs to be better than prompt-level, train a Qwen cum-edit LoRA the
way `qwen_penis_edit_v1` was done (~$3 on vast.ai).

## Scene-dependent notes

- **Contrast matters.** On the Matron's deep crimson skin the ropes read as
  ropes even in the rejected rounds. On a tan man or a silver-white-haired
  woman the white blended with skin and hair into a single mask much more
  readily — those slots needed the material wording most.
- **Golden showers do not have this problem.** "a strong clear golden stream of
  urine arcs from ... splashing across her forehead, cheeks and open mouth" was
  approved on the first seed. The fluid is already described as clear and
  flowing, which is the same principle arrived at by accident.
- Adding semen to a frame is **additive** and works well; adding penetration or
  a limb is **structural** and does not (0/16 — see
  `feedback_outside_shaft_entry_edits`). If the pose is wrong, re-roll the MOSS
  draft instead of editing.
- Watch the refine stage: `qwen_lotf_refine_v1` recomposed one `on_male` draft
  so the man turned away and lost his penis. Check the refine before spending
  seeds on the detail edit.

## Rounds it took (so you do not repeat them)

| Round | Wording | Result |
|---|---|---|
| 1 | "heavily covered in thick white semen, several thick ropes" | solid white mask, face erased |
| 2 | "five or six distinct thick ropes ... separate streaks with bare skin between them" | better on crimson skin, still a mask on tan/white victims |
| 3 | "only THREE thin glistening strands ... at most a third of the face" | readable but the user still called it unrealistic |
| 4 | "six or seven thick glossy ropes ... wet, glossy, translucent at the edges" | rejected — "still not realistic cum" |
| 5 | **material clause above, volume demoted to one subordinate phrase** | **approved** |
