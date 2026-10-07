# 11 minutes to 62 seconds

One MI300X. VSA+TAEH3. 768p · 5s.

Prompt 1, **1344×768**, **5 seconds**, seed 0, one Instinct MI300X. The stock 50-step INT8 path takes **668.15 s** (11:08) to write the MP4. The same prompt with **VSA+TAEH3** takes **62.22 s**. That is **10.7×** on one GPU.

This page continues [[Home]], which stops at **v0.13.0**. That three-SKU scoreboard is unchanged. gfx1151 and gfx90a were not re-timed for the paths below. The new flags stay off unless set, and they are not in the `bench/` scoreboard.

**Process E2E** is `/usr/bin/time` until the muxed MP4. Release: [v0.15.0](https://github.com/alexhegit/h3-hip.c/releases/tag/v0.15.0).

## v0.14.0 — `--fbc`

First-block cache. Every denoiser step still runs block 0. If that residual has barely moved, the rest of the step is skipped. It does not replace `--reuse`, and it does not combine with `--token-reduction`.

On the 50-step, reuse-1, 832×480 · 5 s clip it is the fastest lossy knob on the stock model, and the closest video to dense:

| GPU | dense | `--fbc` | video |
|---|---:|---:|---|
| Strix Halo | 3478 s | **698 s** | 16.68 dB |
| MI300X | 167 s | **53 s** | 16.35 dB |

On 15 s `--reuse 2` only 5 of 11 evaluations skip. Strix Halo **2457 → 2206 s**, still slower than token reduction (**1666 s**) and Sol-Attn (**1787 s**). MI300X **136 s**, a little under `fox-15s.sh` (**146 s**) and slower than `fox-15s-fast.sh` (**118 s**). Audio SNR is worse than Sol-Attn.

## v0.15.0 — three opt-in paths

| flag | what it does |
|---|---|
| `--fasth3-lora` | Merges a dense 4-step LoRA and runs timesteps **999 / 749 / 500 / 250**. Keeps 50 layers and `--reuse 1`. |
| `--taeh3` | Replaces the video VAE with a tiny decoder. Audio VAE stays. The picture is softer. |
| `--vsa` | Sparse video attention. Requires the vsa-datafree adapter on `--fasth3-lora`. |

These three reject `--token-reduction`, `--sol-attn`, `--fbc`, and `--reuse` above 1. TAEH3 and VSA stack. VSA is not another decoder.

Quality is a visual check. The 4-step picture follows the prompt and is a different composition from the 50-step dense clip. TAEH3 is softer. On the 15 s fox canvas the VSA ending has a second person in the office; the FastH3 ending stays one engineer.

```bash
./tools/download_fasth3_lora.sh --dir ./FastH3-4-step-LoRA
./tools/download_fasth3_lora.sh --vsa --dir ./FastH3-4-step-LoRA
./tools/download_taeh3.sh --dir ./FastH3-4-step-LoRA
```

## Two other MI300X canvases

These are not the 768p headline. FastH3 rows are 4 evaluations. The 15 s dense / all-opt / `--fbc` rows keep their own step counts.

**832×480 · 5 s**, seed 42, starship-bridge prompt. 124 frames.

| path | process E2E |
|---|---:|
| dense 50-step | **166.87 s** |
| all-opt (`--token-reduction`) | **127.61 s** |
| `--fbc` | **53.31 s** |
| FastH3 | **30.12 s** |
| FastH3 + TAEH3 | **27.72 s** |
| VSA | **32.61 s** |
| VSA + TAEH3 | **26.02 s** |

**864×480 · 15 s**, seed 42, `bench/fox-15s.sh` prompt. 362 frames. Dense, all-opt, and `--fbc` use 20 steps, 45 layers, reuse 2. FastH3 cannot take those knobs: 4 steps, 50 layers, reuse 1.

| path | process E2E |
|---|---:|
| dense, no token reduction | **213.3 s** |
| `fox-15s.sh` | **146.21 s** |
| `--fbc` | **136.43 s** |
| FastH3 | **108.68 s** |
| FastH3 + TAEH3 | **89.12 s** |
| VSA | **95.06 s** |
| VSA + TAEH3 | **76.72 s** |

[![15 s FastH3 / FastH3+TAEH3](https://raw.githubusercontent.com/alexhegit/h3-hip.c/main/assets/showcase/fox-15s-fasth3-2way-gfx942.jpg)](https://github.com/alexhegit/h3-hip.c/blob/main/assets/showcase/fox-15s-fasth3-2way-gfx942.mp4)

*15 s on MI300X. Left: FastH3 4-step. Right: FastH3 + TAEH3. This clip is the 864×480 canvas, not the 62-second 768p run.*

Ledger: [`docs/perf-runs/MI300X_COMPARE_2026-10-07.md`](https://github.com/alexhegit/h3-hip.c/blob/main/docs/perf-runs/MI300X_COMPARE_2026-10-07.md).

## Prompt 1, 768p, 5 s

**1344×768**, 124 frames, seed 0, the NVlabs `demo_prompt.json` text with duration forced to 5 s. INT8 DiT. One MI300X.

| path | process E2E | denoise | video decode |
|---|---:|---:|---:|
| dense 50-step | **668.15 s** | 623.5 s | VAE 34.4 s |
| all-opt (`--token-reduction`) | **439.64 s** | 395.0 s | VAE 34.3 s |
| FastH3 4-step | **96.51 s** | 49.9 s | VAE 34.2 s |
| VSA + TAEH3 | **62.22 s** | 35.8 s | TAEH3 9.8 s |

NVIDIA published warm times for this workload. Full opt is Sol-Attn plus a cross-step cache on a BF16 50-step model. The H100 cell is 4 GPUs. Ratios below use MI300X process time.

| published cell | time | vs VSA+TAEH3 62.22 s |
|---|---:|---|
| RTX 5090 baseline | 1045.4 s | MI300X 16.8× |
| RTX 5090 full opt | 231.2 s | MI300X 3.72× |
| H100×4 baseline | 81.47 s | MI300X 1.31× |
| H100×4 full opt | 22.89 s | 4×H100 2.72× |

The 62-second path is a 4-step LoRA plus a tiny decoder. The 231.2 s and 22.89 s cells are the stock 50-step model with Sol-Attn and cache. `--fbc` and `--sol-attn` were not run on this 768p fixture.

Ledger: [`docs/perf-runs/MI300X_VS_NVIDIA_768P_2026-10-07.md`](https://github.com/alexhegit/h3-hip.c/blob/main/docs/perf-runs/MI300X_VS_NVIDIA_768P_2026-10-07.md).

## Try the 62-second path

```bash
git checkout v0.15.0
make HIP_ARCH=gfx942 -j$(nproc) h3

./h3 --profile -d /path/to/MiniMax-H3 -p "$(cat prompt1.txt)" \
  --width 1344 --height 768 --seconds 5 \
  --steps 20 --layers 50 --reuse 1 --seed 0 \
  --fasth3-lora ./FastH3-4-step-LoRA/vsa-datafree/adapter_model.safetensors \
  --vsa \
  --taeh3 ./FastH3-4-step-LoRA/taeh3.safetensors \
  -o outputs/prompt1-768p-vsa-taeh3.mp4
```

`--steps 20` is overridden to the four distilled timesteps. `prompt1.txt` is the `prompt` field of NVlabs [`demo_prompt.json`](https://github.com/NVlabs/Sana/blob/sol-engine/models/minimax_h3/demo_prompt.json).
