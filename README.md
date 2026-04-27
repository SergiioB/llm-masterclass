<div align="center">

# 🧠 LLM Masterclass

**An interactive deep dive into how Large Language Models work —  
built directly from the lectures of Andrej Karpathy & Julia Turc.**

[![Open Site](https://img.shields.io/badge/Open-Live_Site-4ecdc4?style=for-the-badge&logo=github&logoColor=white)](https://sergiiob.github.io/llm-masterclass/)
[![Karpathy](https://img.shields.io/badge/Karpathy-3_Videos-6c5ce7?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@AndrejKarpathy)
[![Julia Turc](https://img.shields.io/badge/Julia_Turc-6_Videos-4ecdc4?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@juliaturc1)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

</div>

---

## What is this?

A pair of interactive HTML documents that compress **9 video lectures** (22+ hours) into a searchable, skimmable reference you can keep open while coding. Every section is sourced from the creator's actual words — direct quotes, real examples, zero fabrication.

**No math required.** Concepts are explained with analogies, interactive demos, and visual breakdowns.

| | Karpathy | Julia Turc |
|---|---|---|
| File | [`index.html`](index.html) | [`julia.html`](julia.html) |
| Videos | 3 | 5 |
| Topics | Tokenization, Transformers, Training, RLHF, DeepSeek-R1, AlphaGo | Quantization, GGUF, 1-bit LLMs, FP4 Training, Text Diffusion |
| Demos | 21 interactive | Visual cards & comparisons |
| Works offline | ✅ | ✅ |

---

## 🚀 Quick Start

**Option 1 — Open the live site:**  
👉 **[sergiiob.github.io/llm-masterclass](https://sergiiob.github.io/llm-masterclass/)**

**Option 2 — Run locally:**
```bash
git clone https://github.com/SergiioB/llm-masterclass.git
cd llm-masterclass
# Open index.html in any browser — no server needed
```

Zero dependencies. No install step. No build. Just HTML.

---

## 📺 Source Videos

### Andrej Karpathy — [`index.html`](index.html)

| # | Video | What You'll Learn |
|---|-------|-------------------|
| 1 | [Intro to Large Language Models](https://www.youtube.com/watch?v=7xTGNNLPyMI) | Full training stack, tokenization, inference, RLHF, hallucinations, DeepSeek-R1, AlphaGo Move 37, future of AI |
| 2 | [Let's Build the GPT Tokenizer](https://www.youtube.com/watch?v=EWvNQjAaOHw) | BPE algorithm, tiktoken, tokenization problems, special tokens, multilingual quirks |
| 3 | [Let's Build GPT From Scratch](https://www.youtube.com/watch?v=l8pRSuU81PU) | Self-attention, multi-head attention, Transformer block, training loop, Shakespeare generation |

### Julia Turc — [`julia.html`](julia.html)

| # | Video | What You'll Learn |
|---|-------|-------------------|
| 1 | [Quantization Fundamentals](https://www.youtube.com/watch?v=qoQJq5UwV1c) | What/why/when/how of quantization, fixed-point arithmetic, the Severance analogy |
| 2 | [Reverse-Engineering GGUF](https://www.youtube.com/watch?v=vW30o4U9BFE) | GGML → llama.cpp → GGUF stack, legacy/K/I-quants, importance matrix, mixed precision |
| 3 | [The Myth of 1-Bit LLMs](https://www.youtube.com/watch?v=WBm0nyDkVYM) | BitNet architecture, ternary weights, QAT, straight-through estimator, bitpacking |
| 4 | [Training With Only 4 Bits](https://www.youtube.com/watch?v=-cRedoYETzQ) | FP4 training, Nvidia Tensor Cores, microscaling formats, stochastic rounding |
| 5 | [Text Diffusion](https://www.youtube.com/watch?v=bmr718eZYGU) | AR vs diffusion, Markov chains, LLaDA, mask-based corruption, why BERT was a single-step diffusion model |
| 6 | [Knowledge Distillation](https://www.youtube.com/watch?v=jrJKRYAdh7I) | Proper distillation vs behavioral cloning, soft labels, dark knowledge, temperature origins, co-distillation |

---

## 🎮 Interactive Demos (Karpathy page)

| Demo | What it Shows |
|------|---------------|
| Tokenizer Playground | Type text → see tokens, IDs, and byte lengths in real time |
| BPE Simulator | Step through merge rounds and watch tokens combine |
| Attention Matrix | Visualize which tokens attend to which |
| Training Loss Simulator | Adjust learning rate and watch loss curves change |
| Sampling Methods | Compare greedy, top-k, top-p, and temperature |
| Quantization Calculator | See memory savings at different bit widths |
| RLHF Pipeline | Walk through reward model → PPO alignment |
| ...and 14 more | Explore all of them in the live document |

---

## 🔧 Tech

- **Zero dependencies** — no frameworks, no CDN, no build step
- **Single HTML files** — CSS + JS embedded inline
- **Dark theme** — easy on the eyes for long study sessions
- **Mobile responsive** — works on phones and tablets
- **Works offline** — no network required after download
- **GitHub Pages ready** — push and it's live

---

## 📁 Repo Structure

```
llm-masterclass/
├── index.html          ← Karpathy: 3 videos, 42 sections, 21 interactive demos
├── julia.html          ← Julia Turc: 6 videos, 60+ direct quotes from transcripts
├── README.md           ← You are here
├── CONTRIBUTING.md     ← How to help
├── LICENSE             ← MIT
└── .gitignore
```

Transcripts are excluded from the repo (they're large SRT/cleaned text files used during content extraction).

---

## 📋 Content Accuracy

Every section is built from **actual video transcripts**, not general knowledge:

- **Karpathy sections** follow his video chapter markers with content aligned to what he teaches
- **Julia Turc sections** are constructed from word-for-word transcript extraction — **60+ direct quotes** from 6 videos
- Specific numbers (671B params, $200M training cost, 9× GPU speedup, 1000-2000 tokens/sec) are all verified against transcript text

If you spot anything inaccurate, please [open an issue](../../issues).

---

## 🤝 Contributing

Contributions are welcome! The most valuable help:

- **Watch a video section** and compare it to the document
- **Fix inaccuracies** — wrong quotes, missing context, incorrect numbers
- **Add new educator sections** — other great LLM teachers exist
- **Improve interactive demos** — better visualizations, new demos

See **[CONTRIBUTING.md](CONTRIBUTING.md)** for detailed guidelines.

---

## 🙏 Credits

All educational content belongs to the original creators:

- **Andrej Karpathy** — [YouTube](https://www.youtube.com/@AndrejKarpathy) · [𝕏](https://x.com/karpathy) · [Website](https://karpathy.ai)
- **Julia Turc** — [YouTube](https://www.youtube.com/@juliaturc1) · [Quantization Playlist](https://www.youtube.com/playlist?list=PL4bm2lr9UVG0HvePBXvsceO4yuLC8HhUh)

This is a **study companion**, not a replacement for the original lectures. Watch the videos first, then use this to review and deepen your understanding.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE). The educational content (explanations, analogies, examples) belongs to the original video creators. This repo provides an interactive presentation layer for community learning.

---

<div align="center">

*If this helped you learn, consider ⭐ starring the repo and subscribing to the creators above.*

</div>
