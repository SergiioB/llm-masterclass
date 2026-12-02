# LLM Masterclass

**How AI language models work, from the words you type to the graphics card that runs them.**
A narrated video course in English and Spanish. Each lesson quotes the exact moments of the Andrej Karpathy and Julia Turc lectures it builds on.

**Open it:** https://sergiiob.github.io/llm-masterclass/ · [English](https://sergiiob.github.io/llm-masterclass/course/?lang=en) · [Español](https://sergiiob.github.io/llm-masterclass/course/?lang=es)

No background needed. Every technical word is explained the first time it appears, at a slow pace.

## What is inside

| Part | Lessons | Narration |
|---|---|---|
| I · How AI works | 7 topics, 14 videos, 25 min: from your question to the answer, vectors and layers, attention, training, serving, measuring, local AI | English and Spanish |
| II · A big model on one graphics card | 10 topics, 24 videos, 34 min: bits, quantization, outliers, Hadamard mixing, math vs memory, INT8, experts (MoE), bias correction, KV cache, fitting 27B on 32 GB | English |

Each lesson has:
1. An animated video with captions, step markers and speed control.
2. **What Karpathy and Turc say:** 1 to 3 verbatim quotes from their lectures, a link that opens the video at that minute, and a plain explanation of how it connects to the lesson.
3. Steps, the full transcript, key ideas, a quiz, and in 12 of the 17 topics an interactive lab with numbered things to try: choosing the next word (temperature, top-p), a tokenizer that learns pieces step by step (BPE), training one knob (learning rate), embeddings, context length, batching, outliers, INT8, drift and a 32 GB budget.

The **Sources** button lists every cited lecture and the lessons that cite it.

## Cited lectures

| Author | Lecture |
|---|---|
| Andrej Karpathy | [[1hr Talk] Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g) |
| Andrej Karpathy | [Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI) |
| Andrej Karpathy | [Let's build the GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE) |
| Andrej Karpathy | [Let's build GPT: from scratch, in code, spelled out.](https://www.youtube.com/watch?v=kCc8FmEb1nY) |
| Julia Turc | [Quantization Fundamentals](https://www.youtube.com/watch?v=qoQJq5UwV1c) |
| Julia Turc | [Reverse-engineering GGUF](https://www.youtube.com/watch?v=vW30o4U9BFE) |
| Julia Turc | [The myth of 1-bit LLMs](https://www.youtube.com/watch?v=WBm0nyDkVYM) |
| Julia Turc | [Training models with only 4 bits](https://www.youtube.com/watch?v=-cRedoYETzQ) |
| Julia Turc | [Text diffusion: A new paradigm for LLMs](https://www.youtube.com/watch?v=bmr718eZYGU) |
| Julia Turc | [Knowledge Distillation: How LLMs train each other](https://www.youtube.com/watch?v=jrJKRYAdh7I) |

**How quotes are checked:** the course build compares every quote, word for word, with the YouTube transcript within 30 seconds of the cited time, and stops if one does not match. The lectures and their content belong to their authors; follow the links to watch them.

## How it is made

- Animations are drawn frame by frame with Python and Cairo. A check runs on every animation step so that no two elements touch or overlap.
- Voices run on a local computer, with no cloud services: Kokoro (English) and Piper `es_ES` sharvard (Spanish, Spain accent).
- Plain HTML, CSS and JavaScript. No frameworks, no build step to view it, no tracking. Progress is saved only in your browser.
- Works offline: clone the repo and open `course/index.html`.

## Repo layout

```
index.html        → opens the course
course/
  index.html      → the course player
  concepts/<NN-topic>/c<k>.mp4, .es.mp4, .vtt, .jpg, README.md (full transcript)
karpathy.html, julia.html → old notes pages; now open the course sources (history in git)
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The most useful help: report a lesson that is unclear, a quote that does not fit its lesson, or a mistake, by [opening an issue](../../issues).

## License

[MIT](LICENSE) for this site. Lecture quotes are short excerpts credited to their authors, with links to the original videos.
