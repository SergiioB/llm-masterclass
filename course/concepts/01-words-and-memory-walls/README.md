# 01. Words as Numbers & Two Memory Walls

> **How an AI turns text into numbers and why a 27B model overflows a 32 GB GPU**

- **Length:** 2 slow-paced clips (2.9 min total)
- **Interactive Hub (with live captions, labs & progress):** [`../../index.html`](../../index.html)

## Clips & Full Transcripts

### Part 1: How an AI turns words into numbers (91s)
- **Video:** [`c1.mp4`](./c1.mp4) · **Captions:** [`c1.vtt`](./c1.vtt) · **Poster:** [`c1.jpg`](./c1.jpg)

How do you squeeze a massive AI model and three full novels of conversation onto a single thirty-two-gigabyte desktop graphics card, without making it dumb? Let's start from absolute zero, and take our time. Think of the autocomplete bar on your phone. You type the words, The cat sat on the, and it guesses the next word: mat. A modern language model does that exact same job, only with billions of numbers instead of a tiny list. First, a lookup table converts each word into a list of meaning scores, like furry zero point nine, tiny zero point four, and night-active zero point eight for the word cat. Then those input numbers flow through dozens of layers filled with tiny volume knobs called weights. Inside every single layer, the core operation is dead simple: multiply each input by its knob, and add the results together. Look at the small example on screen: zero point nine times plus two equals plus one point eight, zero point four times minus one equals minus zero point four, and zero point eight times plus three equals plus two point four. Add them up: one point eight minus zero point four plus two point four equals three point eight. Repeat that simple multiply-and-add across billions of knobs, and the highest final score picks the next word.

### Part 2: Two memory walls on one 32 GB GPU (83s)
- **Video:** [`c2.mp4`](./c2.mp4) · **Captions:** [`c2.vtt`](./c2.vtt) · **Poster:** [`c2.jpg`](./c2.jpg)

That simple idea immediately runs into two huge memory walls on a thirty-two-gigabyte graphics card. Memory Wall One is the model's knobs themselves. Take a twenty-seven-billion-knob model. Normally each knob is stored in sixteen-bit precision, which takes two bytes. Multiply twenty-seven billion knobs by two bytes each, and you get fifty-four gigabytes. That overflows a thirty-two-gigabyte card by twenty-two gigabytes before you even type a single word. Shrink each knob to four bits, half a byte, and the raw knobs drop to thirteen point five gigabytes, or about seventeen gigabytes once you add the extra lookup tables and ruler scales. Now look at Memory Wall Two: the conversation notebook, called the K-V cache. As you chat, the AI writes down short memory notes for every word you sent so future words can look back without re-reading the entire history. At full sixteen-bit precision, a long two-hundred-fifty-six-thousand-token chat eats sixteen gigabytes of notes all by itself. Add seventeen gigabytes of model plus sixteen gigabytes of notes, and you hit thirty-three gigabytes. It still overflows. Both walls have to come down.

## Key Takeaways

- Every word becomes a vector of meaning scores (an embedding), like furry = 0.9, tiny = 0.4, night-active = 0.8.
- Each neural-network layer multiplies inputs by learned volume knobs (weights) and sums them up.
- Wall 1 (Model Knobs): 27B weights x 2 bytes (16-bit) = 54 GB — overflows a 32 GB GPU by 22 GB.
- Wall 2 (KV Cache): Saving 16-bit conversation notes for 256,000 tokens (~3 novels) adds another 16 GB.

## Core Formula / Rule

```text
Layer output = sum(input_i x weight_i)   |   27B x 2 B = 54 GB   vs   27B x 0.5 B = 13.5 GB (~17 GB w/ tables)
```

## Where It Breaks / Real-World Limit

4-bit weights alone (~17 GB) still overflow 32 GB once you add a 256K full-precision KV cache (17 + 16 = 33 GB). Both memory walls must fall.

## Self-Check Questions

**Q1:** Why does a 27-billion-parameter model fail to fit on a 32 GB GPU in standard 16-bit precision?

- **A.** 16-bit takes 2 bytes per weight, so 27B x 2 B = 54 GB before you even start a chat.
- **B.** A 32 GB GPU can only hold models with 32 million parameters.
- **C.** Because 16-bit weights cannot be multiplied on a desktop GPU.

<details><summary>Show Answer</summary>

**Answer:** A. 16-bit takes 2 bytes per weight, so 27B x 2 B = 54 GB before you even start a chat.


</details>

**Q2:** What is the KV cache ('conversation notebook')?

- **A.** A permanent hard-drive backup of your chat history.
- **B.** Saved per-word memory notes in GPU RAM so each new word can look back without re-reading the entire prompt.
- **C.** The file that stores the model's 27 billion weights.

<details><summary>Show Answer</summary>

**Answer:** B. Saved per-word memory notes in GPU RAM so each new word can look back without re-reading the entire prompt.


</details>
