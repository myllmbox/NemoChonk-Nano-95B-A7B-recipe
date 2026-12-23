# NemoChonk-Nano-95B-A7B-Preview on one DGX Spark

### v1: [Mistral's NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) on one box

One box, one model, three commands. [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)
(95B MoE, 6.7B active, 1M context, text + image in, text out, built-in MTP) served as shipped. Drafts come from the
model's built-in MTP head with dynamic per-request depth up to 7.

```bash
git clone https://github.com/myllmbox/NemoChonk-Nano-95B-A7B-recipe && cd NemoChonk-Nano-95B-A7B-recipe
./run.sh        # downloads ~59G on first run, then serves an OpenAI-compatible API on :8000
./stop.sh
```

`./view.sh` follows the live log. Everything is set in `recipe.yaml`.

## What is in the image

`myllmbox/nemochonk-nano-95b-a7b-vllm:v1` (`sha256:1d241d5ebf11193773b4d2e576cde46810cf15698075a1a92c570f842f8268ef`) —
Mistral's vLLM fork (`16916ca`) with our GB10 patches (drafting support and tuning, tuned kernels, loading and
prefill/decode optimizations). The details are compiled into the image and not published.

## Measured

One DGX Spark, image v1, the shipped `recipe.yaml`.

| | v1 |
|---|---|
| thinking-on request (pasture + fish), c=1: thinking / answer / peak | 38 / 51 / 63 tok/s |
| max context per request | 1,048,576 tokens |
| KV pool | 3.80M tokens (3,803,360) |
| prefill, 128k-token prompt | 2,813 tok/s |
| first token, 1k prompt | 0.74 s |
| same long prompt again (prefix cache) | 0.46 s to first token (131,200 of 131,277 tokens cached); 1.27 s at 256k |
| code planted in a 30k context, read back | right from a fresh context and from the cache (0.55 s to first token cached, 10.0 s cold) |

**Throughput** (tok/s; thinking off, every stream kept busy, 100-s window after a 20-s warm-up)

| prompt | c=1 | c=2 | c=4 | c=6 | c=8 | c=12 | c=16 |
|---|---|---|---|---|---|---|---|
| code (TypeScript) | 35 | 54 | 88 | 128 | 154 | 198 | 239 |
| mixed | 41 | 55 | 93 | 139 | 164 | 208 | 249 |
| structured (JSON) | 40 | 61 | 97 | 145 | 174 | 222 | 272 |
| prose | 33 | 52 | 80 | 113 | 143 | 185 | 221 |

Prose and code are the slowest: fewer draft tokens are accepted (≈1.5–1.8 tokens per step, against ≈2.1 on
structured output). Prefill: 1,674 tok/s at 1k, peaking at 3,109 tok/s at 32k, 2,813 at 128k, 2,435 at 256k.
The first long prompt after a cold boot compiles kernels once (≈5 s extra); the numbers above are steady state.

## Tuning

- **Thinking**: on by default (`reasoning_effort: high`). Per request: `"chat_template_kwargs": {"reasoning_effort": "low"}`
  or `"off"`.
- **Longer context**: lower `max-model-len` in `recipe.yaml` to free KV for more simultaneous seats (the model's window
  is 1,048,576).
- **Fixed draft depth**: `MBX_DEPTH_MODE: "off"` drafts 7 every step.
- **Host**: `./tune-host.sh` sets `vm.compaction_proactiveness=0` (needs sudo, shows what it runs first): without it the
  kernel's page compactor stalls a Spark serve for 4–5 s every ~37 s.

## Credits

[Mistral AI](https://huggingface.co/mistralai) (the model and vLLM fork) · [vLLM](https://github.com/vllm-project/vllm) ·
[FlashInfer](https://github.com/flashinfer-ai/flashinfer) · [Humming](https://github.com/flashinfer-ai/humming) ·
[Aldo (@azampatti)](https://github.com/azampatti) — issue #1 profiling findings and optimization ideas
