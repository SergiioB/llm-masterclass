# AI End-to-End + B70 Quantization Atlas

A self-paced, 100% offline visual course. Part I explains how AI works end to end, from tokens and attention to training, serving, measurement, and local-AI impact. Part II shows how a 27B LLM plus a 256K-token context fits and runs fast on a single 32 GB Intel Arc Pro B70 GPU. Every voice runs locally, with no cloud APIs: English uses Kokoro-ONNX af_heart, Spanish uses Piper es_ES sharvard (Spain accent). Part I has English and Spanish videos; Part II is narrated in English only for now. The clips use sentence-timed camera focus, zooms, and explanatory overlays.

**Current atlas:** 17 concepts, 38 slow locally voiced clips, about 59 minutes total.

## How to open
1. Double-click `index.html` in any browser (works offline via `file://`, no server required).
2. Or open individual slow concept videos directly inside `concepts/<NN-slug>/c1.mp4`, `c2.mp4`, ...

## Folder structure


### Part I: AI End-to-End

- `concepts/11-ai-end-to-end-map/` — **AI End-to-End: From Prompt to Answer** (2 clips, ~4.6 min)
- `concepts/17-inside-the-model/` — **Inside the Model: Vectors and Layers** (2 clips, ~5.4 min)
- `concepts/12-attention-and-context/` — **Attention & Context: How Words Look Back** (2 clips, ~3.7 min)
- `concepts/13-training-end-to-end/` — **Training: How the Knobs Get Their Values** (2 clips, ~2.9 min)
- `concepts/14-serving-end-to-end/` — **Serving: What Happens After You Press Enter** (2 clips, ~2.8 min)
- `concepts/15-measure-and-optimize/` — **Measure First, Optimize Second** (2 clips, ~2.7 min)
- `concepts/16-local-ai-impact/` — **Why Local AI Matters** (2 clips, ~2.8 min)

### Part II: B70 Quantization Deep Dive

- `concepts/01-words-and-memory-walls/` — **Words as Numbers & Two Memory Walls** (2 clips, ~2.9 min)
- `concepts/02-bits-and-quantization/` — **Bits & Quantization by Hand** (2 clips, ~2.8 min)
- `concepts/03-the-outlier-trap/` — **The Outlier Trap** (2 clips, ~2.7 min)
- `concepts/04-hadamard-mixing/` — **Trick 1: Mix First, Round Second (Hadamard)** (3 clips, ~4.6 min)
- `concepts/05-gpu-math-vs-memory/` — **GPU 101: Math-Limited vs Memory-Limited** (2 clips, ~2.4 min)
- `concepts/06-int8-fast-lane/` — **Trick 2: Match the Chip's 2x INT8 Fast Lane** (3 clips, ~4.3 min)
- `concepts/07-moe-team-grouping/` — **Trick 3: Group Specialist Teams on GPU (MoE)** (3 clips, ~4.1 min)
- `concepts/08-bias-correction/` — **Trick 4: Cancel the Steady Lean (Bias Correction)** (3 clips, ~4.9 min)
- `concepts/09-kv-cache-bias-vs-variance/` — **Trick 5: Compact Conversation Notes (Bias vs Variance)** (2 clips, ~2.5 min)
- `concepts/10-fitting-32gb-budget/` — **Big Picture: Fitting 27B + 3 Novels on 32 GB** (2 clips, ~3.2 min)
