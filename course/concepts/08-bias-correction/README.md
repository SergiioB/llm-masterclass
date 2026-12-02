# 08. Trick 4: Cancel the Steady Lean (Bias Correction)

> **Why steady drift grows like N while wiggle grows like sqrt(N), Word-0 traps, and safety gates**

- **Length:** 3 slow-paced clips (4.9 min total)
- **Interactive Hub (with live captions, labs & progress):** [`../../index.html`](../../index.html)

## Clips & Full Transcripts

### Part 1: Splitting rounding error into steady lean + random wiggle (104s)
- **Video:** [`c1.mp4`](./c1.mp4) · **Captions:** [`c1.vtt`](./c1.vtt) · **Poster:** [`c1.jpg`](./c1.jpg)

Now let's return to accuracy. Even after Hadamard mixing, four-bit or two-bit rounding still leaves tiny imperfections in the knobs. Call the rounding error delta W: true knob minus rounded knob. Most people assume small rounding errors cancel each other out automatically. Often they do not! Let's prove why with a concrete worked example. Suppose a knob's rounding error is delta W equals plus zero point one zero. Now feed in four typical inputs bouncing around an average of three point zero: two point five, three point five, two point eight, and three point two. Multiply each input by plus zero point one zero. You get plus zero point two five, plus zero point three five, plus zero point two eight, and plus zero point three two. Notice something alarming: every single output leans too high! Now split each output error into two parts. Part one is the steady lean: delta W times the average input, plus zero point one zero times three point zero, which is plus zero point three zero. Part two is the random wiggle around that average: minus zero point zero five, plus zero point zero five, minus zero point zero two, plus zero point zero two. That wiggle averages to zero! So if we add one tiny opposite nudge, b equals minus zero point three zero, to the layer's output, the steady lean drops to zero point zero zero, while the knobs stay untouched.

### Part 2: Why steady lean beats wiggle over many steps (N vs sqrt N) (95s)
- **Video:** [`c2.mp4`](./c2.mp4) · **Captions:** [`c2.vtt`](./c2.vtt) · **Poster:** [`c2.jpg`](./c2.jpg)

Wait: why is cancelling a tiny steady lean so much more important than the random wiggle left behind? Let's look at the graph on the left, because this is one of the most useful laws in all of statistics and engineering. Suppose a single step has a tiny steady lean of plus zero point zero five, and a random wiggle of plus or minus zero point zero five. After one step, they look identical. Now run a hundred steps across dozens of layers and thousands of words. Because the steady lean pushes in the exact same direction every single time, it adds up in a straight line: N times the lean. After one hundred steps, a tiny zero point zero five lean grows into a massive drift of five point zero. Random wiggle, on the other hand, bounces left and right like a drunkard's walk. Its steps mostly cancel each other, so its typical size grows only like the square root of N. After one hundred steps, the square root of one hundred is just ten, leaving a tiny zero point five wiggle, ten times smaller than the drift! And look at the right side for one critical pitfall: how do we measure the average input E of x? We must skip token zero, the start-of-text marker. Just like Chapter Three's outlier spike, token zero has a giant artificial activation spike. Include it, and your average gets dragged off course for every normal word that follows.

### Part 3: When re-centering triples accuracy, and when to BLOCK it (92s)
- **Video:** [`c3.mp4`](./c3.mp4) · **Captions:** [`c3.vtt`](./c3.vtt) · **Poster:** [`c3.jpg`](./c3.jpg)

Let's see how much that tiny re-centering nudge actually helps in real life, and when you must refuse to apply it. At extreme two-bit compression, each knob only has four notches total, so the rounding error delta W is huge, and its steady lean drags the model's predictions off a cliff. On our one-hundred-sixty-task test suite, a plain two-bit model scores just thirty-one out of one hundred sixty. Add that single opposite nudge per layer, using under zero point one percent extra memory and less than zero point three percent slowdown, and the score triples to ninety-three out of one hundred sixty, with math jumping from eight to fifty out of sixty! At clean four-bit compression, the knobs are already much closer to the truth, moving gently from two hundred eighty-two to two hundred eighty-four out of three hundred twenty-nine tasks, because random wiggle dominates. Now look at the right side: what if a model's layers are already nicely balanced around zero, or your calibration text does not match real usage? Pushing an already centered pendulum actually knocks it off center and makes answers worse! That is why our pipeline never trusts a nudge blindly. Every candidate must pass a four-domain safety gate: prose, code, chat, and reverse-order prompts. If even one domain regresses, the gate blocks the nudge automatically.

## Key Takeaways

- Rounding error splits cleanly: dW * x = dW * E[x] (steady lean / bias) + dW * (x - E[x]) (zero-mean random wiggle).
- Adding one tiny opposite nudge b = -dW * E[x] to the layer output cancels the steady lean completely (<0.1% size, <0.3% speed).
- Why bias matters more than wiggle: steady lean accumulates linearly like N (100x at N=100), while zero-mean wiggle grows like sqrt(N) (only 10x at N=100).
- Always skip Word 0 (the start-of-text attention sink) when estimating E[x], or one outlier corrupts the entire nudge!
- At 2-bit, BiasCorr triples accuracy (31 -> 93 / 160; math 8 -> 50 / 60). At clean 4-bit, error is already tiny (282 -> 284 / 329). On balanced models, a 4-domain safety gate blocks overshoot.

## Core Formula / Rule

```text
Error = dW * E[x] + dW * (x - E[x])   |   Fix: b = -dW * E[x] (skip token 0)   |   Drift: N vs sqrt(N)
```

## Where It Breaks / Real-World Limit

Never apply blindly: pushing an already balanced model overshoots true center. Every nudge must pass Prose, Code, Chat, and Reverse safety checks.

## Self-Check Questions

**Q1:** Over N = 100 steps, why does a tiny steady lean hurt far more than random zero-mean wiggle of the same per-step size?

- **A.** Steady lean adds up in the same direction (scales as N = 100x), whereas random wiggle mostly cancels out (scales as sqrt(N) = 10x).
- **B.** Random wiggle disappears completely after 10 steps.
- **C.** Steady lean doubles at every step (2^N).

<details><summary>Show Answer</summary>

**Answer:** A. Steady lean adds up in the same direction (scales as N = 100x), whereas random wiggle mostly cancels out (scales as sqrt(N) = 10x).


</details>

**Q2:** Why MUST you skip Word 0 (start-of-text) when measuring the average input E[x]?

- **A.** Word 0 is always empty.
- **B.** Word 0 acts as a giant attention-sink outlier; including it drags E[x] away from normal tokens and corrupts the nudge.
- **C.** Word 0 is stored on the CPU.

<details><summary>Show Answer</summary>

**Answer:** B. Word 0 acts as a giant attention-sink outlier; including it drags E[x] away from normal tokens and corrupts the nudge.


</details>
