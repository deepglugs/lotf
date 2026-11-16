# LLM Combat AI

Legacy of the Fallen can hand combat decisions (enemies and AI-controlled companions) to a language
model instead of the built-in rule-based AI. Any OpenAI-compatible endpoint works: a paid API
(Claude, OpenAI, xAI) or a model you serve yourself. The built-in AI stays as the safety net: any
answer the game cannot use, and any request that fails or times out, is replaced by its move.

## Our trained combat model

We publish a small model trained for exactly this job. It is free to download and run locally.

| Version | Size | Link |
|---|---|---|
| bf16 (full precision) | 9.1 GB | [deepglugs/lotf-combat-qwen3.5-4b](https://huggingface.co/deepglugs/lotf-combat-qwen3.5-4b) |
| NVFP4 (4-bit weights and activations, NVIDIA Blackwell / 50-series cards) | 5.4 GB | [deepglugs/lotf-combat-qwen3.5-4b-nvfp4](https://huggingface.co/deepglugs/lotf-combat-qwen3.5-4b-nvfp4) |

- **What it is:** Qwen3.5-4B with our combat LoRA merged in (v1, checkpoint 1200), trained on about
  9,400 single combat turns from the game. It reads one turn and answers with an action, a target
  and a one-line reason. Apache 2.0, the same licence as the base model.
- **Speed:** about 0.4 s per decision in bf16 and 0.27 s in NVFP4 on our test card. The 27B
  model we used before took 4–12 s.

### Serving it

Serve it with any OpenAI-compatible server, **with thinking switched off**. With vLLM:

```bash
vllm serve deepglugs/lotf-combat-qwen3.5-4b \
    --served-model-name combat \
    --max-num-seqs 8 \
    --default-chat-template-kwargs '{"enable_thinking": false}'
```

Do not send `reasoning_effort` to it: on vLLM that switches thinking back on, the replies come back
as reasoning text the game cannot parse, and every turn falls back to the built-in AI. The game
only sends `reasoning_effort` to x.ai and openai.com endpoints, so a local server is safe.

### Known v1 limitations

- **It does not choose where to stand.** v1 never outputs the grid `move` field, so each fighter is
  still placed by the game's own movement rule; the model picks the action and target from there. A retrained version that also picks its square is next.
- It sometimes chases a summoned creature that has taken a scratch instead of the summoner.
- Now and then it names no target, or repeats a buff it already has (the built-in AI covers the
  first case).

## Setting it up in the game

**Preferences → LLM AI Functionality → Enable**, then under **Enter LLM Settings**:

| Field | Value |
|---|---|
| API Endpoint | your server's base URL, e.g. `http://localhost:8000/v1` (or **Claude** / **OpenAI** / **xAI** presets) |
| Model | the served model name, e.g. `combat` |
| API Key | only if your server or provider needs one |
| Timeout (seconds) | how long to wait before falling back to the built-in AI (default 60) |

If the party's or enemies' moves look exactly like the built-in AI's, check the game log for
`Falling back to simple AI`: it prints the reason (an HTTP error, a timeout, or an answer it could
not parse).
