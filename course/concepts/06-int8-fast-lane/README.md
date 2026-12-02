# 06. Trick 2: Match the Chip's 2x INT8 Fast Lane

> **Why 4-bit x 4-bit always fits INT8 with zero overflow, and when it wins or slows down**

- **Length:** 3 slow-paced clips (4.3 min total)
- **Interactive Hub (with live captions, labs & progress):** [`../../index.html`](../../index.html)

## Clips & Full Transcripts

### Part 1: Decimals vs whole numbers inside the Intel B70 (81s)
- **Video:** [`c1.mp4`](./c1.mp4) · **Captions:** [`c1.vtt`](./c1.vtt) · **Poster:** [`c1.jpg`](./c1.jpg)

Now let's apply that kitchen model directly to our Intel Arc Pro B70 graphics card. That brings us to trick number two: match your math to the chip's fastest lane. First, a plain-English glossary for the short names you see on GPU spec sheets. F-P stands for floating point, which means numbers with decimal points, like zero point three five. I-N-T stands for integer, meaning plain whole numbers like minus five or plus twelve. The number after the letters is simply how many bits each value uses: sixteen, eight, or four. Now look at the actual math hardware built into the Intel B70 silicon. It has no native hardware lane for four-bit decimals or eight-bit decimals. If you feed it standard sixteen-bit decimals, that runs at one-x base speed. But its eight-bit whole-number lane, called INT8, runs at two-x speed, twice as many multiply-adds every single clock tick! So here is the puzzle: our model knobs are stored as four-bit whole numbers with tiny ruler scales. Can we unpack them directly into that double-speed INT8 lane instead of unpacking all the way up to slower sixteen-bit decimals?

### Part 2: Why two 4-bit numbers always fit an 8-bit lane (85s)
- **Video:** [`c2.mp4`](./c2.mp4) · **Captions:** [`c2.vtt`](./c2.vtt) · **Poster:** [`c2.jpg`](./c2.jpg)

Let's check the arithmetic by hand, because there is a gorgeous zero-overflow fact hiding right here. Every four-bit knob notch q is a whole number from minus eight up to plus seven. Now suppose we store each block's tiny ruler scale s as a four-bit whole number representing the integers from one up to sixteen. To feed the GPU's double-speed eight-bit whole-number lane, we multiply each knob notch q by its ruler scale s on the fly. Let's check whether the result can ever spill outside the INT8 lane, which holds every whole number from minus one hundred twenty-eight up to plus one hundred twenty-seven. First test a typical knob: notch plus five times scale sixteen equals plus eighty. Safely inside. Now test the lowest possible extreme corner: minus eight times sixteen equals minus one hundred twenty-eight. It kisses the exact left wall of INT8 with zero overflow! Now test the highest possible extreme corner: plus seven times sixteen equals plus one hundred twelve, leaving fifteen spare slots below plus one hundred twenty-seven. Every single possible combination fits inside the double-speed INT8 lane without clipping a single bit.

### Part 3: Measured results on B70: reading vs writing vs huge prompts (93s)
- **Video:** [`c3.mp4`](./c3.mp4) · **Captions:** [`c3.vtt`](./c3.vtt) · **Poster:** [`c3.jpg`](./c3.jpg)

Now let's look at the real benchmark numbers measured on the Intel Arc Pro B70, and watch how Chapter Five's two speed limits explain all three outcomes immediately. First, reading a prompt of one thousand to four thousand tokens. Remember: prompt reading is math-limited, our packed kitchen. Switching the math engine from sixteen-bit decimals to the double-speed INT8 lane gives the chefs faster stoves, delivering roughly a twenty-five percent real-world speedup. Second, writing an answer one word at a time. Remember: single-word decode is memory-limited. The chefs are already waiting on delivery! Adding a small extra step to pack inputs into INT8 actually costs about ten percent on single-word generation. So a smart server switches lanes automatically: INT8 for prompt reading, standard sixteen-bit unpack for one-word writing. Third, what about giant thirty-two-thousand-token prompts? There, attention has to compare every word against every earlier word. The number of pairs grows like length squared: one thousand tokens is one million pairs, while thirty-two thousand tokens is one billion pairs, a thousand times more work! As attention dominates the clock, the linear-layer speedup naturally shrinks. Honest engineering shows both the win and where it fades.

## Key Takeaways

- FP = floating point (decimals); INT = integer (whole numbers). Intel Arc Pro B70 has no native FP4/FP8 lanes, but its INT8 lane runs 2x faster than FP16.
- Exact arithmetic proof: 4-bit knob q in [-8, +7] times 4-bit scale s in [1, 16] lands strictly in [-128, +112] — fitting INT8 [-128, +127] with zero overflow.
- On B70: math-limited prompt reading speeds up ~25%; memory-limited 1-word decode slows ~10% (extra pack overhead).
- At 32K+ context, quadratic O(N^2) attention pairs (1K -> 1M pairs; 32K -> 1B pairs!) dominate the clock and shrink linear-layer gains.

## Core Formula / Rule

```text
q in [-8, +7], s in [1, 16]   =>   q x s in [-128, +112] subset of INT8 [-128, +127] (0 overflow!)
```

## Where It Breaks / Real-World Limit

Only enable the INT8 lane for math-limited prefill; skip it on single-token decode (~10% overhead) and expect N^2 attention to dominate ultra-long prompts.

## Self-Check Questions

**Q1:** What is the lowest possible product of q in [-8, +7] and s in [1, 16]?

- **A.** -144 (overflows INT8)
- **B.** -128 (-8 x 16 = -128, right on INT8's exact left wall with zero overflow)
- **C.** -112

<details><summary>Show Answer</summary>

**Answer:** B. -128 (-8 x 16 = -128, right on INT8's exact left wall with zero overflow)


</details>

**Q2:** Why does a 32x longer prompt (1K -> 32K tokens) shrink the percentage speedup of an INT8 linear-layer optimization?

- **A.** Because self-attention pairs grow as N^2 (32^2 = 1,024x more pairs: 1M -> 1B), taking over the total runtime.
- **B.** Because INT8 overflows above 16K tokens.
- **C.** Because GPU memory slows down at longer prompts.

<details><summary>Show Answer</summary>

**Answer:** A. Because self-attention pairs grow as N^2 (32^2 = 1,024x more pairs: 1M -> 1B), taking over the total runtime.


</details>
