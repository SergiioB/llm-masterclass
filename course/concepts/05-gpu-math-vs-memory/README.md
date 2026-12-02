# 05. GPU 101: Math-Limited vs Memory-Limited

> **Why reading a prompt (prefill) and writing one word at a time (decode) hit opposite bottlenecks**

- **Length:** 2 slow-paced clips (2.4 min total)
- **Interactive Hub (with live captions, labs & progress):** [`../../index.html`](../../index.html)

## Clips & Full Transcripts

### Part 1: Speed limit 1: Math-limited (reading your prompt) (69s)
- **Video:** [`c1.mp4`](./c1.mp4) · **Captions:** [`c1.vtt`](./c1.vtt) · **Poster:** [`c1.jpg`](./c1.jpg)

We now know how to shrink the knobs cleanly without destroying small values. Before we jump to our next speed tricks, we need a clear mental model of how a graphics card actually spends its time. Every GPU has two completely different speed limits, and the best way to picture them is a restaurant kitchen. Speed limit one happens when the AI reads your prompt, a phase called prefill. Suppose you paste a long document of four thousand words. All four thousand words arrive at the kitchen door at the exact same moment. The GPU brings one tray of knobs from main video memory into the kitchen, and then reuses that exact same tray across all four thousand words before asking for the next tray. The delivery truck barely breaks a sweat. Every chef at the stove is cooking flat out at one hundred percent. Engineers call this math-limited, or compute-bound. How do you speed up a packed kitchen where every chef is already maxed out? Give the chefs faster stoves, meaning faster math lanes on the chip.

### Part 2: Speed limit 2: Memory-limited (writing 1 word at a time) (73s)
- **Video:** [`c2.mp4`](./c2.mp4) · **Captions:** [`c2.vtt`](./c2.vtt) · **Poster:** [`c2.jpg`](./c2.jpg)

Now flip the camera to what happens one second later, when the AI starts writing its answer back to you. Language models generate replies one single word at a time, because word two depends on whatever word one turned out to be. Engineers call this phase decode. Picture that exact same restaurant kitchen, except now only one single diner sits in the dining room. To cook that one word, the GPU still has to haul the entire seventeen-gigabyte model across the memory pipe from video RAM into the chip, multiply by just one word, and throw the weights away until the very next word. Now the chefs are standing around bored at only five to ten percent of their math power, waiting on the delivery truck. Engineers call this memory-limited, or bandwidth-bound. Keep these two speed limits pinned to the top of your mind for the rest of this course. Faster math speeds up prompt reading. Fewer bytes over the memory pipe speeds up writing one word at a time. That single split explains almost every benchmark surprise in AI serving.

## Key Takeaways

- Prefill (reading your prompt): thousands of tokens arrive together, reusing each fetched weight thousands of times. Chefs maxed out -> math-limited (compute-bound).
- Decode (writing 1 word at a time): each new word depends on the last, forcing the GPU to haul all ~17 GB of weights across memory for ONE multiply. Chefs waiting on delivery -> memory-limited (bandwidth-bound).
- Golden Rule of GPU 101: Faster math speeds up prefill; moving fewer bytes speeds up decode.

## Core Formula / Rule

```text
Prefill = high arithmetic intensity (math-limited)   |   1-token Decode = low arithmetic intensity (memory-limited)
```

## Where It Breaks / Real-World Limit

Optimizing math throughput barely moves single-user decode speed, and shrinking weights helps decode far more than huge-batch prefill.

## Self-Check Questions

**Q1:** Why does writing an answer 1 token at a time leave the GPU's math engine ~90% idle?

- **A.** Because each new token must haul the entire ~17 GB model over memory bandwidth before doing just 1 multiply per weight.
- **B.** Because GPUs intentionally throttle during text generation.
- **C.** Because writing text uses the CPU instead of the GPU.

<details><summary>Show Answer</summary>

**Answer:** A. Because each new token must haul the entire ~17 GB model over memory bandwidth before doing just 1 multiply per weight.


</details>
