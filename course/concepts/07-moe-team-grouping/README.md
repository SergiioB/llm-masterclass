# 07. Trick 3: Group Specialist Teams on GPU (MoE)

> **Sort tokens inside GPU memory to cut 24 reloads down to 4 with identical answers**

- **Length:** 3 slow-paced clips (4.1 min total)
- **Interactive Hub (with live captions, labs & progress):** [`../../index.html`](../../index.html)

## Clips & Full Transcripts

### Part 1: What is Mixture of Experts? (And the naive reload trap) (78s)
- **Video:** [`c1.mp4`](./c1.mp4) · **Captions:** [`c1.vtt`](./c1.vtt) · **Poster:** [`c1.jpg`](./c1.jpg)

Our next trick, trick number three, tackles a wildly popular modern AI architecture called Mixture of Experts. In a traditional dense model, every single word wakes up every single knob in the entire network. A Mixture of Experts model works more like a hospital clinic. Instead of every patient seeing every doctor in the building, a tiny receptionist called the router glances at each incoming word and sends it to just one or two specialist teams: maybe Team One for code, Team Two for math, Team Three for story, and Team Four for logic. That keeps the total math small, yet it creates a nasty memory-pipe trap if you run it naively. Watch twenty-four words arrive in mixed-up sentence order: word zero wants Team Two, word one wants Team Four, word two wants Team One, word three wants Team Two again. If the GPU processes words in arrival order, it hauls Team Two's knobs across the memory pipe, drops them, loads Team Four, loads Team One, and then hauls Team Two all over again. Twenty-four words cause twenty-four separate memory loads, thrashing the delivery truck.

### Part 2: Sorting words on the GPU in 3 simple steps (82s)
- **Video:** [`c2.mp4`](./c2.mp4) · **Captions:** [`c2.vtt`](./c2.vtt) · **Poster:** [`c2.jpg`](./c2.jpg)

How do you stop reloading the same specialist team over and over? Group the words by team before you touch the weights! And crucially, do that grouping directly inside GPU memory so you never waste time copying data back to the CPU. It takes three crystal-clear steps. Step one: count how many words want each specialist team. Look at our twenty-four-word batch: seven words want Team One, five want Team Two, eight want Team Three, and four want Team Four. Check the sum: seven plus five plus eight plus four equals twenty-four. Step two: add those counts up to assign each team its starting parking slot, an operation engineers call a prefix sum. Team One starts at slot zero and gets slots zero through six. Team Two starts at seven. Team Three starts at seven plus five, which is twelve. Team Four starts at twelve plus eight, which is twenty. Step three: scatter every word directly into its team's reserved block. Now all seven Team One words sit side by side. The GPU loads Team One's knobs once, finishes all seven words, then loads Team Two once, Team Three once, and Team Four once. Twenty-four memory loads drop straight down to four.

### Part 3: Why answers stay identical, and the batch-size trade-off (88s)
- **Video:** [`c3.mp4`](./c3.mp4) · **Captions:** [`c3.vtt`](./c3.vtt) · **Poster:** [`c3.jpg`](./c3.jpg)

Two natural questions pop up immediately. First: if we shuffled the order of the words to group them by team, did we change the AI's answer? Not by a single bit! Each word is processed independently inside its specialist layer, and the GPU keeps a simple ticket stub recording each word's original position. Once the specialists finish, every output slides right back into its original sentence slot. That property is called permutation invariance: exact same math, exact same output. Second: if loads dropped six times, from twenty-four down to four, why is the measured real-world speedup on our B70 around three point five times instead of six times? Honest answer: grouping eliminates repeated weight loads, yet the GPU still pays for the tiny sort, the actual arithmetic, and reading the inputs and outputs. And check our GPU one-oh-one rule one more time for the batch-size trade-off. On small batches, from one to thirty-two words, the GPU is memory-limited, so compact four-bit knobs win hands down because they move four times fewer bytes. On huge batches, once hundreds of words share each team, the layer flips to math-limited, and plain sixteen-bit knobs without unpacking overhead take the lead.

## Key Takeaways

- Mixture of Experts (MoE) routes each token to only 1-2 specialist teams instead of waking up the whole model.
- Naive arrival-order execution reloads the same team's weights over and over (24 loads for 24 words).
- 3-step on-GPU sort: (1) count words per team [7,5,8,4], (2) prefix sum starting slots [0,7,12,20], (3) scatter words by team -> 4 loads instead of 24!
- Reordering tokens and un-shuffling via index stubs is permutation-invariant: bit-exact same math, ~3.5x faster on B70.
- Batch crossover: 4-bit grouped MoE wins on small memory-limited batches; huge math-limited batches flip back to uncompressed BF16.

## Core Formula / Rule

```text
counts = [7, 5, 8, 4]  ->  starts (prefix sum) = [0, 7, 12, 20]  ->  loads: 24 -> 4 (6x fewer fetches, ~3.5x wall speedup)
```

## Where It Breaks / Real-World Limit

Sorting + fixed router overhead + uneven team sizes keep real speedup around ~3.5x (not 6x), and huge batches flip math-limited where BF16 wins.

## Self-Check Questions

**Q1:** Does sorting tokens by specialist team inside GPU memory change the model's numerical answer?

- **A.** Yes, it approximates the output by ~5%.
- **B.** No — every token hits the exact same specialist weights and gets placed back into its original slot (permutation invariance).
- **C.** Only when batch size is odd.

<details><summary>Show Answer</summary>

**Answer:** B. No — every token hits the exact same specialist weights and gets placed back into its original slot (permutation invariance).


</details>
