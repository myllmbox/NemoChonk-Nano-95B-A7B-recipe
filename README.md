# NemoChonk-Nano-95B-A7B-Preview on one DGX Spark

### v2: [Mistral's NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) on one box — online MXFP8 GDP, FP8 target head, depth-2 MTP (Aldo's issue #1 stack)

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

`myllmbox/nemochonk-nano-95b-a7b-vllm:v2` (`sha256:d71805004923618893b0dec7dacd4db184a7546ddf384bfb4680cf372794e598`) — on the v1 image (same Mistral fork + GB10 patches), plus Aldo's issue #1 stack: online MXFP8 on the 32 BF16 GDP layers, W8A16 FP8 target lm_head (Humming; NVFP4 draft copy kept), fixed depth-2 MTP, 1.5× draft logits, mtp pre-attention shortcut fix, loader mtp-filter/clone, SparseMQA in-place draft metadata. Knobs: `MBX_ALDO_QUANT=1` (all online quantizations), `MBX_ALDO_OPT=1` (non-quant optimizations). —
Mistral's vLLM fork (`16916ca`) with our GB10 patches (drafting support and tuning, tuned kernels, loading and
prefill/decode optimizations). The details are compiled into the image and not published.

## Measured

One DGX Spark, image v2, the shipped `recipe.yaml`.

| | v2 | v1 |
|---|---|---|
| thinking-on request (pasture + fish), c=1: thinking / answer / peak | **52 / 69 / 76** tok/s | 38 / 51 / 63 |
| max context per request | 1,048,576 tokens | same |
| KV pool | 4,725,828 tokens | 3,803,360 |
| prefill, 128k-token prompt | **3,182 tok/s** | 2,813 |
| first token, 1k prompt | **0.72 s** | 0.74 s |
| same long prompt again (prefix cache) | 0.82 s first token at 128k · 0.64 s at 256k | 0.46 / 1.27 |
| code planted in a 30k context, read back | right from a fresh and cached context (9.25 s cold / 0.76 s warm; 29,568 tokens cached) | 10.0 / 0.55 |

**Throughput** (tok/s; thinking off, every stream kept busy, 100-s window after a 20-s warm-up)

| prompt | c=1 | c=2 | c=4 | c=6 | c=8 | c=12 | c=16 |
|---|---|---|---|---|---|---|---|
| code (TypeScript) | 50 | 80 | 123 | 158 | 186 | 235 | 276 |
| mixed | 59 | 89 | 136 | 168 | 197 | 242 | 291 |
| structured (JSON) | 63 | 97 | 137 | 184 | 209 | 255 | 314 |
| prose | 44 | 71 | 113 | 144 | 173 | 212 | 258 |

(v1: code 35→239, mixed 41→249, structured 40→272, prose 33→221.) Prefill (`--prefill`, cold prompt): 1k 1,699 ·
8k 3,130 · 16k 3,481 · 32k 3,572 · 64k 3,475 · 128k 3,182 · 192k 2,938 · 256k 2,715 tok/s; decode at 256k 46.6 tok/s
(v1: 2,435 tok/s at 256k).

## Tuning

- **Thinking**: on by default (`reasoning_effort: high`). Per request: `"chat_template_kwargs": {"reasoning_effort": "low"}`
  or `"off"`.
- **Longer context**: lower `max-model-len` in `recipe.yaml` to free KV for more simultaneous seats (the model's window
  is 1,048,576).
- **Fixed draft depth**: `MBX_DEPTH_MODE: "off"`, `num_speculative_tokens: 2` (Aldo: depth 2 beat dynamic 1..7); set `MBX_DEPTH_MODE: dynamic` to re-enable the MBX depth policy.
- **Aldo knobs**: `MBX_ALDO_QUANT: "1"` = online MXFP8 on the 32 BF16 GDP layers + W8A16 FP8 target lm_head (Humming; draft keeps NVFP4 copy); `"0"` disables all online quantizations. `MBX_ALDO_OPT: "1"` = mtp shortcut fix, 1.5× draft logit scale, loader `mtp_` filter + `.clone()`, SparseMQA in-place draft metadata; no quantization. `linear-backend: humming` selects the MXFP8/FP4 kernels (v1 used b12x).
- **Original BF16 draft**: `draft_lm_head_quantization: nvfp4` gives the MTP drafter a private NVFP4 copy of the lm_head (target verifies with its own FP8 head).
- **Host**: `./tune-host.sh` sets `vm.compaction_proactiveness=0` (needs sudo, shows what it runs first): without it the
  kernel's page compactor stalls a Spark serve for 4–5 s every ~37 s.

## Credits

[Mistral AI](https://huggingface.co/mistralai) (the model and vLLM fork) · [vLLM](https://github.com/vllm-project/vllm) ·
[FlashInfer](https://github.com/flashinfer-ai/flashinfer) · [Humming](https://github.com/flashinfer-ai/humming) ·
[Aldo (@azampatti)](https://github.com/azampatti) — issue #1 profiling findings and optimization ideas
