# Widening finished scene art — use a Qwen edit, not a chroma pad

For extending a detailed scene (a cave shrine, a lit room, anything with real
objects in the new area), hand the **narrower image straight to a Qwen
keep-image edit and ask for the wider canvas**. No chroma block, no padding, no
paste-back.

```bash
uv run tools/gin.py <prompt.txt> --provider qwen \
  --image <narrow_source.png> --size 2560x1080 --qwen-resolution 1664 \
  --seed <s> --url http://192.168.69.44:<port> --output <out.webp>
```

Prompt shape that worked (shrine statue 10, 2026-11-21):

> Extend this picture outward to the left and to the right onto a wider canvas.
> Keep everything already in the picture exactly as it is — \<name the subject,
> its pose, and the fixed scene elements\> — all unchanged and in the same place.
> Add new scene on the left and on the right that continues the same \<setting\>:
> \<two or three concrete things to draw: carved cave rock with ledges, damp
> stone, more lit candles of different heights with bright flames and warm pools
> of light\>. The added areas must be as sharp, as detailed and as warmly lit as
> what is already there, flowing on continuously with no visible seam.

Result: seamless, same colour grade across the full width, subject untouched
(pose, face and a previously repaired groin all preserved), candles and rock
extended coherently. Three seeds, all three usable.

**The output comes back 1088 tall for a 1080 request — crop `(0,4,2560,1084)`.**

## Why the chroma-pad recipe fails here

`skills/outpaint` pads with magenta and asks the model to replace the strips.
That works when the new area is plain (the succubus wings against a flat grey
studio backdrop). On detailed scene art it failed four different ways in one
session:

1. **Klein re-renders the whole frame** at a slightly different grade and
   exposure. Pasting the original centre back then leaves a hard vertical seam
   and a colour step — the frame reads as three panels. An "edge detail" metric
   says it improved (0.78 → 5.65) because detail went up; it cannot see the
   seam. Do not trust that metric alone — look at the frame.
2. **Not pasting the centre back lets the subject drift**, so the choice is
   between a seam and a changed figure.
3. **Klein sometimes ignores the magenta entirely**, returning raw magenta
   blocks (seeds 52, 63) or leaving every strip untouched (the narrow-strip
   test).
4. **It invents instead of continuing** — on the Queen of Sin's wings it drew
   detached rectangular wing slabs in the pad strips rather than finishing the
   wingtips. A second, wider pass made that worse.

## Better still: don't outpaint

The cleanest results all session came from generating at the final aspect in the
first place. Offering 16, rebuilt natively at 2560x1088 through
`moss_lotf` → Qwen refine → `qwen_penis_edit_v1`, was sharp edge to edge with
nothing to blend. The Queen of Sin's wings were cheaper to fix at the anchor
(reseed until the wingspan fits the frame) than to outpaint afterwards — and
because they fit, rmbg kept them (1-15 px lost against ~10,000 on a clipped set).

Order of preference:

1. Generate at the target aspect natively.
2. Qwen edit-extension from the narrower image (this document).
3. Chroma pad + paste-back — only for plain, featureless backgrounds.
