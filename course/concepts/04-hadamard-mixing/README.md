# 04. Trick 1: Mix First, Round Second (Hadamard)

> **Spread spikes with pure adds and subtracts, prove exact cancellation, and pick block size**

- **Length:** 3 slow-paced clips (4.6 min total)
- **Interactive Hub (with live captions, labs & progress):** [`../../index.html`](../../index.html)

## Clips & Full Transcripts

### Part 1: Mixing 4 knobs by hand (the Hadamard trick) (91s)
- **Video:** [`c1.mp4`](./c1.mp4) · **Captions:** [`c1.vtt`](./c1.vtt) · **Poster:** [`c1.jpg`](./c1.jpg)

So how do you tame a giant spike without throwing away any information? Trick number one: mix the knobs before you round them. This uses a classic mathematical pattern called a Hadamard transform, and the magic is that it uses nothing but additions and subtractions, zero slow multiplications. Let's trace a four-knob example completely by hand: ten, zero, zero, zero. Stage one pairs neighbors. Add ten plus zero to get ten, and subtract ten minus zero to get ten. The bottom pair is zero and zero. Already, the spike has split across two lanes. Stage two pairs across halves. Add lane zero plus lane two, ten plus zero equals ten. Subtract lane zero minus lane two, ten minus zero equals ten. Do the same for lanes one and three. Now all four lanes hold ten. Finally, divide by two, which is the square root of four, to keep the total energy unchanged. We land on five, five, five, five. Check the energy: ten squared is one hundred. And five squared plus five squared plus five squared plus five squared is still exactly one hundred! Yet the peak dropped in half, from ten down to five. Across sixteen knobs, the peak drops four times smaller, from ten down to two point five, shrinking the ruler so the quiet knobs survive.

### Part 2: Why mixing never scrambles the answer (99s)
- **Video:** [`c2.mp4`](./c2.mp4) · **Captions:** [`c2.vtt`](./c2.vtt) · **Poster:** [`c2.jpg`](./c2.jpg)

Wait a second. A sharp viewer should immediately stop and ask: if you blend all the knobs together before saving them, why doesn't that scramble the AI's answer? Let's prove it first on two real numbers, so you can feel it in your bones. Suppose our original knobs are ten and zero, and our live input numbers are two and three. Multiply and add: ten times two plus zero times three equals twenty. Remember that target: twenty. Now mix the knobs with a two-by-two Hadamard: add and subtract, then divide by the square root of two, about one point four one four. Both knobs become seven point zero seven. Now apply that exact same mix to the incoming inputs two and three. Two plus three divided by square root of two gives plus three point five four. Two minus three divided by square root of two gives minus zero point seven one. Now multiply the mixed knobs by the mixed inputs. Seven point zero seven times three point five four equals twenty-five. Seven point zero seven times minus zero point seven one equals minus five. Twenty-five minus five equals twenty. An exact match! In linear algebra, a reversible energy-preserving mix like this is called an orthogonal transform: H times H transpose equals the identity. Mix the stored knobs once offline, mix live inputs on the fly, and the two mixes cancel out cleanly.

### Part 3: One mix per block: why 64 beats 128 on a 704-wide layer (83s)
- **Video:** [`c3.mp4`](./c3.mp4) · **Captions:** [`c3.vtt`](./c3.vtt) · **Poster:** [`c3.jpg`](./c3.jpg)

There is one very practical engineering detail to get right with Hadamard mixing. A real neural network layer can be thousands of knobs wide. You do not mix all of them in one giant lump. Instead, you slice the layer into fixed power-of-two blocks, like sixty-four or one hundred twenty-eight knobs at a time, and run one fast butterfly mix inside each block. Look at what happens on a real layer from our model whose width is seven hundred four knobs. Try block size one hundred twenty-eight first. Five full blocks take you to six hundred forty knobs. That leaves a sixty-four-knob tail hanging off the right edge. Because it is only half a block, the mixing code has to pad it with zeros or fall back to an unmixed slow path, breaking uniformity. Now try block size sixty-four. Eleven blocks times sixty-four equals seven hundred four, with zero remainder. Every single knob sits inside an exact full block, and every block gets the same clean butterfly mix. Notice the trade-off: bigger blocks spread spikes across more neighbors, while smaller blocks fit more layer widths cleanly and stay faster in tiny on-chip memory. Always check that your block size divides the layer width.

## Key Takeaways

- A Hadamard transform mixes a block of weights using ONLY additions and subtractions (zero multiplications) plus a 1/sqrt(N) scale.
- On [10, 0, 0, 0], two butterfly stages turn it into [5, 5, 5, 5]: same total energy (100 = 100), half the peak!
- Across 16 weights the peak drops by sqrt(16) = 4x (10 -> 2.5); across real layers rulers tighten ~3x so small weights survive.
- Mixing both weights and live inputs never changes the answer because H x H^T = I (orthogonal transform).
- Choose a power-of-two block size (like 64) that divides the layer width cleanly (704 / 64 = 11 exact blocks; 128 leaves a 64-weight tail).

## Core Formula / Rule

```text
(W H^T)(H x) = W (H^T H) x = W x    |    Energy: 10^2 = 100 = 5^2 + 5^2 + 5^2 + 5^2
```

## Where It Breaks / Real-World Limit

Block size must divide layer width cleanly (e.g. 64 on a 704-wide Gemma 4 layer), and live inputs need a fast on-the-fly butterfly pass.

## Self-Check Questions

**Q1:** Why does mixing weights with a Hadamard matrix H NOT scramble the layer's output?

- **A.** Because neural networks ignore weight order.
- **B.** Because we apply the exact same orthogonal mix H to the live input x, and H^T H = I cancels out cleanly.
- **C.** Because Hadamard only changes weights equal to zero.

<details><summary>Show Answer</summary>

**Answer:** B. Because we apply the exact same orthogonal mix H to the live input x, and H^T H = I cancels out cleanly.


</details>

**Q2:** Why does block size 64 beat block size 128 on a 704-wide layer?

- **A.** 704 / 64 = 11 exact blocks with zero remainder, whereas 704 / 128 = 5.5 leaves an awkward half-block tail.
- **B.** 128 is not a power of two.
- **C.** 64 uses 2x fewer weights than 128.

<details><summary>Show Answer</summary>

**Answer:** A. 704 / 64 = 11 exact blocks with zero remainder, whereas 704 / 128 = 5.5 leaves an awkward half-block tail.


</details>
