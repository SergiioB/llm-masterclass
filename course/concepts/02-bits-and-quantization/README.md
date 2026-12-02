# 02. Bits & Quantization by Hand

> **From 65,536 floating-point patterns down to a 16-notch 4-bit ruler**

- **Length:** 2 slow-paced clips (2.8 min total)
- **Interactive Hub (with live captions, labs & progress):** [`../../index.html`](../../index.html)

## Clips & Full Transcripts

### Part 1: What is a bit? From 65,536 patterns to 16 notches (78s)
- **Video:** [`c1.mp4`](./c1.mp4) · **Captions:** [`c1.vtt`](./c1.vtt) · **Poster:** [`c1.jpg`](./c1.jpg)

So how do you shrink a number from sixteen bits down to four bits? Let's make sure the word bit feels completely concrete. One bit is just a single light switch: zero or one, giving two choices. Two bits give two times two, four choices. Four bits give sixteen choices. Eight bits give two hundred fifty-six. And sixteen bits give sixty-five thousand five hundred thirty-six distinct patterns. Every extra bit simply doubles the number of choices on your ruler. Now here is an honest detail many explainers skip. A sixteen-bit floating-point ruler does not space its notches evenly. It packs millions of ultra-fine notches near zero and spreads them wider for large values, like a logarithmic ruler. A four-bit integer ruler is much simpler: just sixteen evenly spaced notches, labeled minus eight through plus seven. Why sixteen instead of minus eight to plus eight? Because zero takes one of the sixteen slots, leaving eight negative slots and seven positive ones. Trading sixty-five thousand patterns for sixteen notches shrinks the file four times smaller. Now let's test that ruler by hand.

### Part 2: Rounding knobs by hand (worked example) (88s)
- **Video:** [`c2.mp4`](./c2.mp4) · **Captions:** [`c2.vtt`](./c2.vtt) · **Poster:** [`c2.jpg`](./c2.jpg)

Quantization sounds intimidating, yet the recipe has just three steps of basic division and rounding. Let's work through a real set of sixteen smooth knobs, all sitting gently between minus zero point five and plus zero point five. Step one: choose the spacing between notches. Take the biggest magnitude in the group, zero point five, and divide by seven, the highest positive notch. Zero point five divided by seven equals zero point zero seven one. That is one ruler step. Step two: divide each knob by that step and round to the nearest whole number. Take plus zero point three five: divide by zero point zero seven one, you get four point nine three, which rounds cleanly to notch plus five. Take minus zero point two two: divide by zero point zero seven one, you get minus three point one, which rounds to notch minus three. Take plus zero point four eight: it lands right on notch plus seven. Step three: whenever the AI needs that knob later, multiply the notch back by the spacing. Five times zero point zero seven one gives zero point three five five, within half a hundredth of the original. When knobs are smooth, four-bit rounding keeps nearly every bit of detail.

## Key Takeaways

- Each extra bit doubles your choices: 1 bit = 2, 2 bits = 4, 4 bits = 16, 16 bits = 65,536 patterns.
- 16-bit floating point is logarithmic (dense near zero, wide far out); 4-bit integer has 16 evenly spaced notches (-8 to +7).
- Quantization is 3 steps: step = max(|w|) / 7, notch = round(w / step), restore = notch x step.
- On smooth weights (-0.5 to +0.5), step = 0.071 and every restored weight lands within <= 0.036 (half a step).

## Core Formula / Rule

```text
step = max(|w|) / 7    |    q = round(w / step) in [-8, +7]    |    w_hat = q x step
```

## Where It Breaks / Real-World Limit

Uniform 4-bit quantization only works cleanly when all weights sharing one ruler sit in a similar range.

## Self-Check Questions

**Q1:** Why does a signed 4-bit ruler run from -8 to +7 instead of -8 to +8?

- **A.** Hardware designers randomly banned +8.
- **B.** 4 bits give 16 slots total: 8 negative (-8..-1), 1 slot for zero, and 7 positive (+1..+7).
- **C.** Negative numbers take fewer bits than positive numbers.

<details><summary>Show Answer</summary>

**Answer:** B. 4 bits give 16 slots total: 8 negative (-8..-1), 1 slot for zero, and 7 positive (+1..+7).


</details>

**Q2:** With step = 0.071, what notch does w = +0.35 round to?

- **A.** Notch 0
- **B.** Notch +5 (0.35 / 0.071 = 4.93 -> 5)
- **C.** Notch +7

<details><summary>Show Answer</summary>

**Answer:** B. Notch +5 (0.35 / 0.071 = 4.93 -> 5)


</details>
