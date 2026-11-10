# h3-hip.c wiki

HIP port of [antirez/h3.c](https://github.com/antirez/h3.c) for **AMD GPUs**. One tree — pass `HIP_ARCH` for **Strix Halo (gfx1151)**, **MI210 (gfx90a)**, or **MI300X (gfx942)**. The GPU backend is pure HIP so the same MiniMax-H3 CLI and model stack run on ROCm.

[![h3-hip.c ident](https://raw.githubusercontent.com/alexhegit/h3-hip.c/main/assets/showcase/h3-hip-ident.jpg)](https://github.com/alexhegit/h3-hip.c/blob/main/assets/showcase/h3-hip-ident.mp4)

*Project ident — 864×480, 56 frames, `--steps 20 --layers 50 --reuse 1`. Click for the MP4.*

**Project page:** [alexhegit.github.io/h3-hip.c](https://alexhegit.github.io/h3-hip.c/)  
**Code:** [alexhegit/h3-hip.c](https://github.com/alexhegit/h3-hip.c) · **Release:** [v0.16.0](https://github.com/alexhegit/h3-hip.c/releases/tag/v0.16.0)  
**Weights:** [MiniMaxAI/MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3)  
**Upstream:** [antirez/h3.c](https://github.com/antirez/h3.c) · **CUDA sibling:** [alexhegit/h3-spark.c](https://github.com/alexhegit/h3-spark.c)

Current tagged line: **v0.19.0** (2026-11-10): the Radeon AI PRO R9700 and ComfyUI through `h3 --serve` ([[ComfyUI]]). `h3 --info` prints `h3-hip 0.19.0`. The three-SKU table below is still the **v0.13.0** scoreboard. v0.14.0 `--fbc` and the MI300X 768p path: [[11 minutes to 62 seconds]]. Strix Halo rocWMMA VSA and the tiled TAEH3 conv are the last section of that page. INT8 DiT stays the default. How the older levers work: [[Optimizations]].

## Where it stands (v0.13.0)

Same MiniMax-H3 checkpoint, same CLI knobs, one `HIP_ARCH` per binary. Complete muxed MP4s (video + audio). **Process E2E** is `/usr/bin/time` until the muxed MP4. **DiT total** is not time-to-MP4.

| Preset | Strix Halo (gfx1151) | MI210 (gfx90a) | MI300X (gfx942) |
|--------|---------------------:|---------------:|----------------:|
| fox-s2 process E2E | ~85–90 s (I/O) | **11.2 s** | **10.6 s** |
| fox-fast process E2E | ~2 min (I/O) | **19.5 s** | **9.8 s** |
| 15 s cinematic, dense, no TR | **40 min 4 s** | **12 min 12 s** | **199 s** |
| 15 s `./bench/fox-15s.sh` (TR 4:30) | **26 min 56 s** | **8 min 13 s** | **149 s** |
| 15 s 1344×768 | — | — | dense **947 s** / TR **612 s** / Sol **719 s** |

fox-s2 / fox-fast are **512² · 22 frames**. 15 s cinematic is **864×480 · 362 frames**. 1.0MP is **1344×768 · 362 frames**. TR / Sol-Attn are **lossy** and off by default. Reproduce: [[Long video]]. Full tables: [[Performance]].

Halo short-clip E2E is still NVMe-bound. v0.12.0 MI300X 15 s no-TR was **213 s** (the older 3.3 / 5.2 / 179.5 cells were **DiT total**).

## What's new in v0.13.0

* **Quality-path CDNA flash SDPA** — K/V prefetch + P-tile LDS pad. 864×480 · 15 s dense on MI300X **215 → 199 s** (md5-identical vs the pre-prefetch kernel).
* **Sol-Attn past 64k tokens** — 1344×768 · 15 s is 109k tokens; static LDS path for ≤1024 KV tiles is unchanged ([issue #10](https://github.com/alexhegit/h3-hip.c/issues/10)).
* **1.0MP 15 s three-way** (not stacked): dense **947 s**, `--token-reduction` **612 s** (16.9 dB), `--sol-attn` **719 s** (17.7 dB).

## What's new in v0.12.0

v0.11.0 (2026-09-03) was the three-product line plus VAE tiles / INT8 workspace / sampler knobs. v0.12.0 keeps that tree and adds:

* **INT8 DiT default on all ISAs** (v0.11.x was opt-in on CDNA; `H3_INT8_MLP=0` restores BF16).
* **Fused gate + AdaLN** (plus INT8 quantize) in the DiT residual — denoise “other” / launch cut, not a new checkpoint.
* **Per-step token-reduction schedule** (`H3_TOKEN_REDUCTION_SCHEDULE`); `./bench/fox-15s.sh` and **`fox-15s-fast.sh`** as canonical long-video scripts.
* **Three-SKU retune** on 2026-09-12 (`bench/` presets + 15 s no-TR).
* **FP8 DiT** on gfx942 only (`H3_FP8_MLP=1`, experimental, hipBLASLt E4M3 FNUZ).
* **`--serve`** loopback HTTP daemon (protocol v1alpha, experimental).

`--sol-attn` (lossy long SDPA) is **measured on all three SKUs** on the current `sol-attn` line. It is opt-in, off by default, and is **not** in the v0.12.0 tarball. Write-up: [`docs/SOL_ATTN.md`](https://github.com/alexhegit/h3-hip.c/blob/sol-attn/docs/SOL_ATTN.md) · [[Optimizations]].

## v0.11.0 → v0.12.0

Same prompts and cinematic knobs. v0.11.0 rows are the **INT8 quality path** from [`docs/PERFORMANCE.md`](https://github.com/alexhegit/h3-hip.c/blob/main/docs/PERFORMANCE.md) (Halo 2026-09-03, MI210 2026-09-02, MI300X 2026-09-02). The previous wiki Home quoted MI210 **BF16** 12 min 11 s and MI300X fox-s2 **~16 s** (BF16); those are not the INT8 columns below.

### Quality path (dense SDPA, no token reduction)

| Preset | SKU | v0.11.0 | v0.12.0 | vs v0.11.0 |
|--------|-----|--------:|--------:|-----------:|
| 15 s E2E | Halo | **40 min 46 s** | **40 min 4 s** | **−1.7%** |
| 15 s denoise | Halo | 36 min 38 s (2198 s) | 36 min 7 s (2167 s) | **−1.4%** |
| 15 s E2E | MI210 | **12 min 25 s** (INT8) | **12 min 12 s** | **−1.7%** |
| 15 s denoise | MI210 | 11 min 00 s (660 s) | 10 min 47 s (647 s) | **−2%** |
| 15 s E2E | MI300X | **3 min 46 s** (226 s) | **179.5 s** | **−21%** |
| 15 s denoise | MI300X | 3 min 39 s | 176.2 s | **−19%** |
| fox-s2 E2E | MI210 | 11.13 s | **11.16 s** | ~flat (I/O) |
| fox-s2 E2E | MI300X | **~14 s** | **3.3 s** | load path; denoise was already 0.34 s → **0.29 s** |
| fox-fast E2E | MI300X | **~12 s** | **5.2 s** | denoise 1.86 s → **1.94 s** |
| fox-s2 / fox-fast E2E | Halo | I/O band | I/O band | unchanged story |

The MI300X **15 s** cut is the GPU headline (fused residual + retune on a faster SDPA baseline). The MI300X **fox-s2 / fox-fast E2E** cut is mostly weight I/O, not denoise.

### Speed path (lossy; do not quote as quality)

| 15 s E2E | v0.11.0 | v0.12.0 | Notes |
|----------|--------:|--------:|-------|
| Halo | **27 min 3 s** (TR + INT8 VAE + sampler) | **26 min 56 s** (`fox-15s.sh` TR 4:30) | same ballpark; **20 min 44 s** with `fox-15s-fast.sh` |
| MI210 | **8 min 21 s** (all-opts) | **8 min 13 s** (`fox-15s.sh`) | **6 min 18 s** fast script |
| MI300X | **~2.4 min** (all-opts) | **114.7 s** (`fox-15s.sh`) | **83.1 s** fast script; TR denoise **−37%** vs no-TR on all three SKUs |

v0.11 “all-opts” stacked sampler + INT8 VAE + TR. v0.12 `fox-15s.sh` is TR 4:30 on the retuned tree. Directionally comparable; not a single-flag A/B.

Strix Halo **v0.9.0** fox-s2 md5 `1731f95c4aa582597cf83d57f46b8f9e`. Default 512 px VAE tiles: `34507f07…`. Details: [[Performance]].

## Clips generated on Strix Halo (gfx1151)

Every clip below came out of this HIP build on a Strix Halo iGPU. Click a poster for the MP4. H3 cannot render readable captions, so any on-screen title was added with ffmpeg after generate.

| | |
|---|---|
| [![Fox](https://raw.githubusercontent.com/alexhegit/h3-hip.c/main/assets/showcase/t2va-fox.jpg)](https://github.com/alexhegit/h3-hip.c/blob/main/assets/showcase/t2va-fox.mp4)<br>**T2VA fox** — 512² · 22f · `--layers 50 --reuse 1` | [![Linux 35](https://raw.githubusercontent.com/alexhegit/h3-hip.c/main/assets/showcase/linux35.jpg)](https://github.com/alexhegit/h3-hip.c/blob/main/assets/showcase/linux35.mp4)<br>**Linux 35 tribute** — 864×480 · 56f · untitled |
| [![Ident draft](https://raw.githubusercontent.com/alexhegit/h3-hip.c/main/assets/showcase/h3-hip-ident-draft-raw.jpg)](https://github.com/alexhegit/h3-hip.c/blob/main/assets/showcase/h3-hip-ident-draft-raw.mp4)<br>**Ident draft** — 512×288 · 56f · untitled | [![AMD developer community](https://raw.githubusercontent.com/alexhegit/h3-hip.c/main/assets/showcase/amd-developer-community-raw.jpg)](https://github.com/alexhegit/h3-hip.c/blob/main/assets/showcase/amd-developer-community-raw.mp4)<br>**AMD developer community** — Ref2VA · 864×480 · untitled |

Knobs and full prompts: [[Showcase]]. Long T2VA: [[Long video]]. Halo 15 s dense / TR / Sol-Attn triptych: [fox-15s-3way-compare-gfx1151.mp4](https://github.com/alexhegit/h3-hip.c/blob/sol-attn/assets/showcase/fox-15s-3way-compare-gfx1151.mp4).

## Try it

```bash
git clone https://github.com/alexhegit/h3-hip.c.git
cd h3-hip.c
git checkout v0.12.0
make HIP_ARCH=gfx1151 -j$(nproc) h3   # or HIP_ARCH=gfx90a / gfx942

./h3 --profile -d /path/to/MiniMax-H3 \
  -p "A red fox walks through fresh snow." \
  --width 512 --height 512 --frames 22 \
  --steps 20 --layers 50 --reuse 1 \
  -o outputs/fox.mp4
```

Full setup: [[Getting started]].

## Pages

* [[Getting started]] — `HIP_ARCH`, build, generate, tests
* [[T2VA pipeline]] — models and dtypes
* [[Showcase]] — gfx1151 clips and reproduce commands
* [[Long video]] — 10 s / 15 s cinematic, `--token-reduction`
* [[ComfyUI]] — render from ComfyUI through `h3 --serve`
* [[Optimizations]] — INT8, flash SDPA, TR, Sol-Attn, and the three-SKU scoreboard
* [[Performance]] — fox-s2 / fox-fast / long T2VA scoreboard
* [[Known issues]] — HIP gaps that do not block default T2VA
* [[CLI]] — flags that matter on this port

README stays the short front door. This wiki is the longer user guide. Engineering KEEP/REJECT logs stay in-tree under `docs/perf/` and are not mirrored here.
