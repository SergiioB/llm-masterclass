# AI 6. Measure First, Optimize Second

> **Why a speed number needs its shape, and where the real optimization levers live**

- **Length:** 2 slow-paced clips (2.7 min total)
- **Interactive Hub (with live captions, labs & progress):** [`../../index.html`](../../index.html)

## Clips & Full Transcripts

### Part 1: A speed number needs its shape (86s)
- **Video:** [`c1.mp4`](./c1.mp4) · **Captions:** [`c1.vtt`](./c1.vtt) · **Poster:** [`c1.jpg`](./c1.jpg)

A speed number on its own means almost nothing. Forty tokens per second sounds good. But you have to ask: which model? With what rounding of the weights? With which program? With what conversation length? How many users at once? With what power limit? That full description is the shape of the measurement. If you change just one part, you may be measuring a different system. A short message can hide how long the reading phase takes. A test with a single user can hide what happens when there are many. A model that is already loaded can hide how long it takes to start. And a faster program may be changing the answers without anyone noticing. To measure honestly, you compare in a controlled way. Keep everything the same, except the one thing you want to test. Measure several times, because heat, the chip's clocks, and other programs add noise. And check that the answers are still correct, not just that they come faster. That is why, in this project, every number comes with its shape. The shape is not paperwork. It is what lets another person repeat the measurement.

### Part 2: The optimization lever map (76s)
- **Video:** [`c2.mp4`](./c2.mp4) · **Captions:** [`c2.vtt`](./c2.vtt) · **Poster:** [`c2.jpg`](./c2.jpg)

With the shape of the measurement clear, the map of tricks makes more sense. Quantization stores the weights with fewer digits. They take less memory, they are read faster, and bigger models fit. A better kernel is a graphics card program that does the same calculation with fewer wasted steps. Compressing the notebook allows longer conversations. But if you compress it too much, the model remembers worse. Grouping users gets more total work done, in exchange for more complicated scheduling. Speculative decoding uses a fast helper that proposes several words. Then the big model checks them all at once. Some models are made of several specialists. Grouping the words by specialist avoids loading the same weights again and again. Each trick attacks a different bottleneck. And each one carries a risk. The right question is not whether a trick is good. The right question is: which bottleneck does it attack, measured in what shape, and what test proves the answers are still the same?

## Key Takeaways

- A benchmark number needs its shape: model revision, quantization, engine, patch stack, context, concurrency, power cap, and cache state.
- Controlled comparisons change one variable at a time and repeat measurements to separate signal from noise.
- Optimization levers attack different bottlenecks: weight bytes, kernel efficiency, KV memory, batching, speculation, and expert grouping.
- Speed is not a win until correctness evidence shows the output still matches the reference closely enough for the workload.

## Core Formula / Rule

```text
result = number + shape + correctness evidence    |    one variable per A/B arm
```

## Where It Breaks / Real-World Limit

No single lever is universally best. The right choice depends on the bottleneck, the workload, the hardware, and the cost of changed output.

## Self-Check Questions

**Q1:** Why is '40 tokens/sec' incomplete as a benchmark result?

- **A.** It lacks the shape: model, quant, engine, context, concurrency, cache state, and hardware conditions.
- **B.** Because tokens/sec can never be measured.
- **C.** Because all models generate exactly 40 tokens/sec.

<details><summary>Show Answer</summary>

**Answer:** A. Without the shape, nobody can reproduce the measurement or know whether it applies to their workload.

</details>

**Q2:** Which lever mainly reduces repeated expert weight loads in MoE models?

- **A.** Grouping tokens by expert inside GPU memory.
- **B.** Raising sampling temperature.
- **C.** Increasing the chat font size.

<details><summary>Show Answer</summary>

**Answer:** A. MoE grouping sorts independent tokens by expert so each expert's weights can be loaded fewer times.

</details>

