# AI 4. Training: How the Knobs Get Their Values

> **Prediction error, gradients, pretraining, instruction tuning, and what the weights really store**

- **Length:** 2 slow-paced clips (2.9 min total)
- **Interactive Hub (with live captions, labs & progress):** [`../../index.html`](../../index.html)

## Clips & Full Transcripts

### Part 1: How training nudges billions of knobs (89s)
- **Video:** [`c1.mp4`](./c1.mp4) · **Captions:** [`c1.vtt`](./c1.vtt) · **Poster:** [`c1.jpg`](./c1.jpg)

Training starts with a very simple loop. The model is shown a real text. The next word is hidden. And the model is asked to guess it. Imagine the correct word is mat, but the model gives it only a twenty percent chance. To measure how badly it did, a number called the loss is calculated. It is like a grade for the mistake. If the model gives the correct word a high chance, the loss is small. If it gives it a low chance, the loss is large. Then comes the key question, for every knob in the model: if I turn it a tiny bit, does the error go up or down, and by how much? The answer is called the gradient. It is one slope for each knob. It tells you which way to turn, and how hard. With those slopes, the program turns billions of knobs, each one a tiny bit. A single adjustment teaches almost nothing. The power comes from repeating it over enormous amounts of text. Over time, the adjustments that help the model guess right stay. The ones that get in the way are corrected. The final model is not a list of rules written by hand. It is a compressed statistical machine, shaped by millions of corrected mistakes.

### Part 2: From raw text prediction to a useful assistant (82s)
- **Video:** [`c2.mp4`](./c2.mp4) · **Captions:** [`c2.vtt`](./c2.vtt) · **Poster:** [`c2.jpg`](./c2.jpg)

A useful assistant usually goes through several stages of training. The first, and the biggest, is pretraining. The model learns to guess the next word in books, code, and web pages. That is how it learns grammar, facts, ways of reasoning, and formats. But it is not yet a careful assistant. Next comes instruction tuning. It is shown examples of questions with good answers, so it learns to follow directions. Then, preference tuning. People, or sometimes other models, rank several answers from best to worst. The model learns to prefer the best ones. Every stage includes evaluation. It measures how often the model is right, when it refuses to answer, and where it fails. All of this matters when you run a model on your own computer. Its behavior does not depend only on how it is built. It depends on the data, on the training recipe, and on the choices made at each stage. All of that is frozen inside the weights. When you speed up a model, you can make it cheaper or faster. But you should not quietly turn it into a different model.

## Key Takeaways

- Training repeatedly predicts hidden tokens, measures loss, computes gradients, and nudges weights downhill.
- One update teaches almost nothing; the behavior comes from enormous repeated batches of prediction errors.
- Pretraining teaches language, facts, code, and patterns. Instruction tuning teaches prompt-following shape. Preference tuning shifts answer style and safety behavior.
- The released weights freeze architecture, data mixture, training recipe, alignment choices, and evaluation pressure into one artifact.

## Core Formula / Rule

```text
loss = -log P(correct token)    |    weight_new = weight_old - learning_rate x gradient
```

## Where It Breaks / Real-World Limit

Inference optimization can change cost and speed, but it should not silently change the trained behavior frozen into the weights.

## Self-Check Questions

**Q1:** What does a gradient tell the trainer?

- **A.** How a tiny change to each weight would increase or decrease the loss.
- **B.** Which token the user typed first.
- **C.** How many tokens fit in the KV cache.

<details><summary>Show Answer</summary>

**Answer:** A. A gradient is a slope for each weight. The optimizer uses those slopes to reduce future prediction error.

</details>

**Q2:** What does instruction tuning add after pretraining?

- **A.** Examples of prompts paired with helpful answers, teaching the shape of following directions.
- **B.** A new GPU memory format.
- **C.** A tokenizer that removes all punctuation.

<details><summary>Show Answer</summary>

**Answer:** A. Pretraining teaches broad prediction skill. Instruction tuning makes the model behave more like a useful assistant.

</details>

