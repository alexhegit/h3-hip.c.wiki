# Performance

Headline numbers for the **v0.13.0** three-SKU scoreboard (2026-09-21). v0.12.0 / v0.11.0 stay as tagged baselines. v0.14.0 `--fbc` and v0.15.0 FastH3 / VSA / TAEH3, including Prompt 1 at 768p in **62.22 s**, are on [[11 minutes to 62 seconds]]. Timed SKUs: **Strix Halo (gfx1151)**, **MI210 (gfx90a)**, **MI300X (gfx942)**. Build with an explicit `HIP_ARCH` ([[Getting started]]). Wall time moves with page-cache state; treat **E2E as a band**. **Denoise GPU** is the stable GPU figure.

In-tree copy: [`docs/PERFORMANCE.md`](https://github.com/alexhegit/h3-hip.c/blob/main/docs/PERFORMANCE.md). Narrative for the pre-v0.14 levers: [[Optimizations]].

## Current release — v0.13.0 (2026-09-21)

`h3 --info` prints `h3-hip 0.13.0`. Default DiT is **INT8** on all three ISAs. Cells below are **process E2E** unless noted.

| Preset | Strix Halo (gfx1151) | MI210 (gfx90a) | MI300X (gfx942) |
|--------|---------------------:|---------------:|----------------:|
| fox-s2 process E2E | ~85–90 s (I/O) | **11.2 s** | **10.6 s** |
| fox-fast process E2E | ~2 min (I/O) | **19.5 s** | **9.8 s** |
| 15 s cinematic E2E (no TR) | **40 min 4 s** | **12 min 12 s** | **199 s** |
| 15 s `./bench/fox-15s.sh` | **26 min 56 s** | **8 min 13 s** | **149 s** |
| 15 s 1344×768 | — | — | dense **947 s** / TR **612 s** / Sol **719 s** |

Strix Halo **v0.9.0** fox-s2 md5 `1731f95c4aa582597cf83d57f46b8f9e`. Default 512 px VAE tiles: `34507f072c5cabbde6592b3f70b8fa35`.

Halo 15 s quality path: denoise **36 min 7 s**, VAE **171 s** (2×1 @ 480 px), DiT peak **27.9 GiB**. vs v0.11.0 quality (40 min 46 s / 2198 s denoise): E2E **−1.7%**, denoise **−1.4%**. TR 4:30 vs this no-TR denoise: **−37%** on all three SKUs. Details: [[Long video]].

```bash
# fox-s2 — HIP A/B smoke (gfx1151 md5 gate)
./h3 --profile -d /path/to/MiniMax-H3 \
  -p "A red fox walks through fresh snow." \
  --width 512 --height 512 --frames 22 --steps 2 --layers 35 --reuse 1 \
  -o outputs/fox-s2.mp4

# fox-fast — upstream tutorial “first fast video”, without --show
./h3 --profile -d /path/to/MiniMax-H3 \
  -p "A red fox walks through fresh snow in a pine forest. Medium tracking shot, natural winter light, realistic fur, soft footsteps and wind." \
  --width 512 --height 512 --frames 22 --steps 20 --layers 45 --reuse 2 \
  -o outputs/fox-fast.mp4
```

`--reuse 2` on 20 steps yields **11** DiT evaluations. fox-s2 / fox-fast are complete ~0.9 s MP4s. Showcase fox uses `--layers 50 --reuse 1` and is **not** the fox-fast scoreboard.

## v0.11.0 (2026-09-03) — previous tag

| Preset | Strix Halo (gfx1151) | MI210 (gfx90a) | MI300X (gfx942) |
|--------|---------------------:|---------------:|----------------:|
| fox-s2 E2E | ~85–90 s (I/O) | **11.13 s** (INT8) | **~14 s** (INT8) |
| fox-fast E2E | ~2 min (I/O) | **19.54 s** (INT8) | **~12 s** (INT8) |
| 15 s cinematic E2E | **40 min 46 s** | **12 min 25 s** (INT8) / **12 min 11 s** (BF16) | **3 min 46 s** |

Halo 15 s all-opts (TR + INT8 VAE): **27 min 3 s**. MI210 all-opts: **8 min 21 s**. MI300X all-opts: **~2.4 min**.

v0.11.x INT8 was **opt-in on CDNA**; wiki Home previously quoted MI210 BF16 and MI300X fox-s2 **~16 s** (BF16). Compare INT8→INT8 against v0.12.0.

## v0.11.0 → v0.12.0 (quality path)

| | Halo 15 s | MI210 15 s (INT8) | MI300X 15 s |
|--|----------:|------------------:|------------:|
| v0.11.0 E2E | 40 min 46 s | 12 min 25 s | 3 min 46 s |
| v0.12.0 E2E | **40 min 4 s** | **12 min 12 s** | **179.5 s** |
| Δ E2E | **−1.7%** | **−1.7%** | **−21%** |

MI300X short-clip E2E dropped **~14 s → 3.3 s** (fox-s2) and **~12 s → 5.2 s** (fox-fast) because weight I/O moved; denoise was already 0.34 s / 1.86 s on v0.11.0 INT8.

Optional **`--token-reduction`** (off by default). Do not replace the tagged quality-path row with TR numbers.

| | quality path (v0.12.0) | **`--token-reduction`** (`fox-15s.sh`) |
|--|--:|--:|
| Strix Halo (gfx1151) 15 s E2E | **40 min 4 s** | **26 min 56 s** |
| MI210 (gfx90a) 15 s E2E | **12 min 12 s** | **8 min 13 s** |
| MI300X (gfx942) 15 s E2E | **179.5 s** | **114.7 s** |

`--sol-attn` is a separate opt-in on the current tree (not v0.12.0): Halo 15 s no-TR E2E **−27%** / SDPA **−42%**; MI210 **−18%** / **−29%**; MI300X **−11%** / **−33%**. See [`docs/SOL_ATTN.md`](https://github.com/alexhegit/h3-hip.c/blob/sol-attn/docs/SOL_ATTN.md).

## Strix Halo (gfx1151) history

| When | fox-s2 E2E | fox-fast E2E | What landed |
|------|-----------:|-------------:|-------------|
| 2026-08-18 | ~257 s | — | First HIP profile |
| 2026-08-19 | ~117 s | — | INT8 DiT, faster load I/O |
| 2026-08-22 | — | ~213 s | First fox-fast measure |
| **v0.9.0** | **83–87 s** | **95 s** | WMMA kernels; weights in VRAM carveout |
| **v0.10.0** | same on gfx1151 | **~18 s** on gfx90a | Dual ISA; MI210 MFMA flash |
| **v0.11.0** | ~85–90 s I/O | ~2 min I/O | gfx942; 512 px VAE tiles; 15 s **40 min 46 s** |
| **v0.12.0** | ~85–90 s I/O | ~2 min I/O | fused AdaLN; TR schedule; 15 s **40 min 4 s**; MI300X **179.5 s** |
