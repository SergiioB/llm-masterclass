# 10. Big Picture: Fitting 27B + 3 Novels on 32 GB

> **Transparent gigabyte-by-gigabyte budget and your complete 5-tool engineering playbook**

- **Length:** 2 slow-paced clips (3.2 min total)
- **Interactive Hub (with live captions, labs & progress):** [`../../index.html`](../../index.html)

## Clips & Full Transcripts

### Part 1: Adding up every gigabyte on one 32 GB GPU (96s)
- **Video:** [`c1.mp4`](./c1.mp4) · **Captions:** [`c1.vtt`](./c1.vtt) · **Poster:** [`c1.jpg`](./c1.jpg)

Let's put every single piece together and audit the real gigabytes on our thirty-two-gigabyte Intel Arc Pro B70, with zero hand-waving. First, put two hundred fifty-six thousand tokens into human scale. That is roughly three full-length novels, around six hundred book pages of code, logs, or chat held in active memory at once. Look at the three bars. On top, a full sixteen-bit model needs fifty-four gigabytes before you even open a chat. It never fits. In the middle, four-bit mixed knobs shrink the model to roughly seventeen gigabytes, specifically sixteen point eight two gigabytes for the four-bit knobs, lookup tables, and ruler scales, plus zero point one four gigabytes for small runtime buffers. Add sixteen gigabytes of uncompressed sixteen-bit conversation notes, and you hit thirty-three gigabytes. Still one gigabyte over the thirty-two-gigabyte wall! Now look at the bottom bar: keep those exact same sixteen point eight two gigabytes of knobs and zero point one four gigabytes of buffers, and add compact three-point-five-bit mixed conversation notes at just three point five six gigabytes. Add them up: sixteen point eight two plus zero point one four plus three point five six equals twenty point five two gigabytes! The whole model plus three full novels fits comfortably with roughly eleven gigabytes to spare.

### Part 2: Your 5-tool playbook: why each works, and its honest limit (95s)
- **Video:** [`c2.mp4`](./c2.mp4) · **Captions:** [`c2.vtt`](./c2.vtt) · **Poster:** [`c2.jpg`](./c2.jpg)

Take a moment to look back at how far we climbed from that simple phone-autocomplete example. You now hold a complete five-tool engineering playbook, and even better, you know both why each tool works and its honest limit. Tool one: Hadamard mix before rounding. It spreads outlier spikes so small knobs survive four-bit rounding. Limit: pick a block size that divides your layer width cleanly. Tool two: pack four-bit weights into the GPU's double-speed INT8 whole-number lane. It speeds up math-limited prompt reading by about twenty-five percent. Limit: skip it on memory-limited single-word writing, and expect attention's length-squared growth to dominate giant prompts. Tool three: group Mixture-of-Experts words by team on the GPU so each specialist loads once. Limit: huge batches flip math-limited, where uncompressed weights win back the lead. Tool four: cancel the steady lean with one opposite nudge per layer to stop linear drift, tripling broken two-bit scores. Limit: skip token zero and always gate across domains so you never overshoot a balanced model. Tool five: mix and round conversation notes to crush variance. Limit: tiny non-zero bias, yet three times less total error. That is how twenty-seven billion knobs and three novels of memory fit cleanly onto one thirty-two-gigabyte desktop graphics card.

## Key Takeaways

- Human scale: 256,000 tokens = roughly 3 full-length novels (~600 book pages) held live in GPU memory.
- Exact budget on 32 GB Intel Arc Pro B70: 16.82 GB (4-bit mixed weights + word tables) + 0.14 GB (recurrent state) + 3.56 GB (compact 3.56-bit 256K KV notes) = 20.52 GB total (~11.4 GB free).
- Every single trick has a clear superpower AND an honest boundary condition — knowing both is real systems engineering.

## Core Formula / Rule

```text
16.82 GB (4-bit model) + 0.14 GB (state) + 3.56 GB (256K KV) = 20.52 GB  <  32.0 GB  (~11.4 GB headroom!)
```

## Where It Breaks / Real-World Limit

20.52 GB is measured tensor memory before live runtime workspace/scratch buffers — leaving ~11.4 GB gives comfortable headroom for real serving.

## Self-Check Questions

**Q1:** If you compress a 27B model to 4-bit (~17 GB) but leave a 256K KV cache at full 16-bit (16 GB), what happens on a 32 GB GPU?

- **A.** It fits easily with 10 GB spare.
- **B.** 17 + 16 = 33 GB -> it STILL overflows the 32 GB GPU! You need compact KV notes (3.56 GB) to bring total to ~20.5 GB.
- **C.** The GPU automatically compresses KV notes to 1 bit.

<details><summary>Show Answer</summary>

**Answer:** B. 17 + 16 = 33 GB -> it STILL overflows the 32 GB GPU! You need compact KV notes (3.56 GB) to bring total to ~20.5 GB.


</details>
