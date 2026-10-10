# 11 minutes to 62 seconds

One MI300X. VSA+TAEH3. 768p · 5s.

Prompt 1, **1344×768**, **5 seconds**, seed 0, one Instinct MI300X. The stock 50-step INT8 path takes **668.15 s** (11:08) to write the MP4. The same prompt with **VSA+TAEH3** takes **62.22 s**. That is **10.7×** on one GPU.

This page continues [[Home]], which stops at **v0.13.0**. That three-SKU scoreboard is unchanged. The tables below are MI300X. gfx90a was not re-timed. Strix Halo is the last section. The new flags stay off unless set, and they are not in the `bench/` scoreboard.

**Process E2E** is `/usr/bin/time` until the muxed MP4. MI300X numbers: [v0.15.0](https://github.com/alexhegit/h3-hip.c/releases/tag/v0.15.0). Halo section: [v0.16.0](https://github.com/alexhegit/h3-hip.c/releases/tag/v0.16.0).

## Where the 10.7× comes from

On this 768p clip the stock path spends **623.5 s** of **668 s** inside the denoiser, and **471 s** of that is attention. The video VAE is another **34 s**. Four different cuts hit those two piles. They are not four names for the same trick.

| cut | what changes | what stays |
|---|---|---|
| fewer steps | 50 Euler steps become 4 | all 50 DiT layers, every token |
| skip a quiet step | block 0 runs; the other 49 blocks may not | the stock checkpoint and schedule |
| fewer tokens in attention | each video query attends a top slice of video tiles | prefix tokens stay dense |
| smaller decoder | a conv stack replaces the video VAE | the same latents; audio VAE unchanged |

The 50-to-4 step change is the large one: **668 s → 96.5 s**. Sparse attention then takes denoise from **49.9 s to 35.8 s**. The tiny decoder takes video decode from **34.2 s to 9.8 s**. Stacked, that is **62.22 s**. The 4-step picture is a different schedule, so this is a faster clip, not the dense clip with the same frames.

## v0.14.0 — `--fbc`

Consecutive denoiser steps refine the same latent. Their transformer outputs stay close through the middle of the schedule. First-block cache uses block 0 as a witness for the whole stack: it always runs that block, compares its residual with the previous step, and adds the cached tail from the remaining blocks when the accumulated relative L2 stays under **0.15**. Small moves add up, so a full step still happens once the sum crosses the line. The first and last **2** steps always run every block. Lossy. It does not replace `--reuse`, and it does not combine with `--token-reduction`.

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

**4-step LoRA.** The adapter is folded into the loaded weights at startup (`W += B @ A`, plus a residual diff). The network width does not change. What changes is the sampler: those weights were trained to land the clip in four visits, at timesteps 999, 749, 500, and 250, instead of walking all 50. `--steps` is ignored. Every layer still runs, four times.

**Tiny decoder.** H3's video VAE is a large transformer over the latents. TAEH3 is a short stack of convolutions on the same latent grid: ×16 in space and ×4 in time, in chunks of 5 latent frames. The checkpoint is about **22 MB**. It does not touch the audio VAE, so dialogue and effects still come from the full audio decoder. The picture is softer because the spatial prior is smaller.

**Sparse video attention.** Video tokens are packed into **4×4×4** cubes, 64 tokens each. Text, condition, and audio tokens are tiled separately and never share a tile with video; those prefix tiles stay dense for every query. A video query keeps every prefix tile and only the top `(1 − sparsity)` video tiles. The default sparsity is **0.9**. On this 768p clip that keeps **67 of 660** video tiles. Dropped tiles are not zeroed. A learned gate, `to_gate_compress`, mixes a cheap tile-mean branch back in: `output = fine + coarse × gate`. The fine branch is the selected tiles. The coarse branch is why a hard top-k does not punch a hole in the frame.

These three reject `--token-reduction`, `--sol-attn`, `--fbc`, and `--reuse` above 1. TAEH3 and VSA stack. VSA is not another decoder. Sol-Attn, on the [[Home]] page, is a different sparse attention: it thresholds scores on the stock 50-step model and does not use this gate.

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

## Strix Halo, v0.16.0

Same three flags, different GPU. gfx1151, 32 GiB VRAM carveout. 768p is outside this machine's target. The 5 s fixture is **832×480**, seed 42, 124 frames. The 15 s fixture is the fox canvas, **864×480**, 362 frames.

Two kernels exist only because this ISA is wave32.

**VSA fine attention.** CDNA uses the wave64 MFMA kernel. gfx1151 does not. The scalar fine kernel made 5 s SDPA **271 s**, slower than dense FastH3. The wave32 rocWMMA kernel follows the same fragment map as dense gfx1151 SDPA and brings that SDPA to **38 s**. `H3_VSA_MFMA=0` keeps the scalar kernel.

**TAEH3 conv.** The first decoder wrote one pixel at a time and reloaded the input for every output channel. The tiled kernel keeps a 16×8 tile, plus the 3×3 border, in on-chip memory and reuses it across 32 output channels (16 for the 1×1 layers). `H3_TAEH3_NAIVE=1` restores the per-pixel kernel. On the 5 s VSA clip the muxed file matches that per-pixel run byte for byte.

| path | E2E | decode |
|---|---|---|
| 5 s VSA + TAEH3 | **226.69 s** (−8.4% vs 247.59 s) | **6.689 s** (−76%, 4.2× vs 28.111 s) |
| 15 s fox FastH3 + TAEH3 | **1435.79 s** (−16% vs 1706.16 s) | **19.475 s** (−92%, 12.6× vs 245.291 s) |

The 5 s baseline is the same VSA command with the per-pixel conv. The 15 s baseline is that FastH3 command with the full video VAE, so the 12.6× is a smaller decoder plus the tiled conv. About 44 s of the 270 s end-to-end gap is denoise variance between the two launches. Peaks stay **23.897 GiB** (5 s VSA) and **29.522 GiB** (15 s).

`./bench/fox-15s-fasth3.sh` reproduces the 15 s row. It is not a scoreboard preset.

Ledger: [`docs/perf-runs/HALO_FASTH3_2026-10-09.md`](https://github.com/alexhegit/h3-hip.c/blob/main/docs/perf-runs/HALO_FASTH3_2026-10-09.md).
