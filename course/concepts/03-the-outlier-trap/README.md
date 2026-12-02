# 03. The Outlier Trap

> **How one giant knob (+10) stretches the ruler 20x and wipes 15 small knobs to zero**

- **Length:** 2 slow-paced clips (2.7 min total)
- **Interactive Hub (with live captions, labs & progress):** [`../../index.html`](../../index.html)

## Clips & Full Transcripts

### Part 1: One giant spike stretches the ruler (73s)
- **Video:** [`c1.mp4`](./c1.mp4) · **Captions:** [`c1.vtt`](./c1.vtt) · **Poster:** [`c1.jpg`](./c1.jpg)

Everything worked beautifully on those sixteen smooth knobs. Now watch how fragile that simple ruler is. Keep fifteen of those knobs completely untouched, still sitting politely between minus zero point five and plus zero point five. Change just one single knob into a giant spike at plus ten. In real language models, spikes like this happen all the time on special features and control signals. Remember our rule: all sixteen knobs in the group share the exact same four-bit ruler, because storing a separate ruler for every single knob would waste all the memory we are trying to save. So the ruler has to stretch wide enough to reach plus ten. Look at step one now: biggest magnitude ten divided by seven equals one point four three per notch. Just moments ago, one notch was zero point zero seven one. Now one notch is twenty times wider. Look at where those fifteen small knobs live on this stretched ruler: every single one of them is now trapped in the tiny gap right around zero, halfway to the very first notch.

### Part 2: Kill-shot arithmetic: 15 knobs vanish to zero (89s)
- **Video:** [`c2.mp4`](./c2.mp4) · **Captions:** [`c2.vtt`](./c2.vtt) · **Poster:** [`c2.jpg`](./c2.jpg)

Let's run the exact same three-step rounding recipe with our new stretched step of one point four three, and watch what happens to those same three small knobs from two minutes ago. First, take plus zero point three five. Divide zero point three five by one point four three. You get zero point two four. Round zero point two four to the nearest whole number, and you get zero. Multiply back by one point four three: still zero. One hundred percent of that knob's value is gone. Next, take minus zero point two two. Divide by one point four three: minus zero point one five. Rounds to zero. Take plus zero point four eight, almost the largest normal knob in the group. Divide by one point four three: plus zero point three four. Still less than half a notch. Still rounds to zero. In fact, any knob between minus zero point seven one and plus zero point seven one falls inside the dead zone and gets erased completely. Out of sixteen notches on our ruler, fourteen sit empty. Only notch plus seven and notch zero get used. And remember our plain definition of error: true knob minus rounded knob. When fifteen knobs round to zero, all the subtle grammar and facts stored in them become pure error.

## Key Takeaways

- All weights in a block (e.g. 16 or 64 weights) share ONE ruler scale to save memory.
- Raise just ONE weight to +10, and step jumps 20x from 0.071 to 10 / 7 = 1.43.
- Any weight smaller than half a step (between -0.71 and +0.71) rounds straight to ZERO.
- 14 of the 16 ruler notches go completely unused, and all 15 normal weights suffer 100% error.

## Core Formula / Rule

```text
step = 10 / 7 = 1.43   ->   dead zone = [-0.715, +0.715]   ->   0.35 / 1.43 = 0.24 -> 0!
```

## Where It Breaks / Real-World Limit

You cannot just give every single weight its own floating-point scale — storing 16-bit scales per weight would destroy the 4x memory savings.

## Self-Check Questions

**Q1:** When one outlier (+10) forces step = 1.43, what happens to a normal weight of +0.48?

- **A.** It rounds to +1 (+1.43).
- **B.** 0.48 / 1.43 = 0.34, which is below 0.5, so it rounds to 0 and loses 100% of its information.
- **C.** It stays unchanged at +0.48.

<details><summary>Show Answer</summary>

**Answer:** B. 0.48 / 1.43 = 0.34, which is below 0.5, so it rounds to 0 and loses 100% of its information.


</details>
