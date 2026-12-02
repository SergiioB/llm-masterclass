# AI 1. AI End-to-End: From Prompt to Answer

> **Follow one sentence through tokens, vectors, transformer layers, probabilities, and sampling**

- **Length:** 2 slow-paced clips (4.6 min total)
- **Interactive Hub (with live captions, labs & progress):** [`../../index.html`](../../index.html)

## Clips & Full Transcripts

### Part 1: The complete prompt-to-answer pipeline (147s)
- **Video:** [`c1.mp4`](./c1.mp4) · **Captions:** [`c1.vtt`](./c1.vtt) · **Poster:** [`c1.jpg`](./c1.jpg)

Let's follow, without hurrying, one complete trip inside an AI chat. Before we talk about tricks and speed, it helps to see the whole road. It all starts when you type a sentence and press Enter. The first step is not intelligent at all. It is pure bookkeeping. The computer only sees characters, and every character is a number. A program called a tokenizer cuts your text into small pieces. We call each piece a token. Sometimes a token is a whole word. Sometimes it is half a word, a punctuation mark, or a space. Each token has an ID number, like a membership number. So your sentence becomes a short list of numbers. That ID number says nothing about meaning. So a table swaps each number for a longer list of numbers, called a vector. That list does hold clues about meaning. Those vectors enter a stack of layers. Each layer is one stage of calculation, and the model has many of them, one on top of another. Two things happen in every layer. First, each token looks at the earlier words to understand the context. That is called attention. Then a small calculator adjusts each token on its own. After the last layer, the model gives a score to every word that could come next. Those scores are still raw. They are called logits. A calculation called softmax turns them into percentages. Together, they add up to one hundred. Then one single word has to be chosen. The simplest way is to always pick the one with the highest percentage. You can also add a little controlled randomness, so the answers are not always the same. That is what the temperature and top p settings are for. The chosen word is added to the text, and the whole trip repeats for the next word. That is the complete road. From text to tokens. From tokens to vectors. From vectors through the layers. From the layers to percentages. And from percentages to one new word.

### Part 2: Training vs inference: what changes and what stays frozen (128s)
- **Video:** [`c2.mp4`](./c2.mp4) · **Captions:** [`c2.vtt`](./c2.vtt) · **Poster:** [`c2.jpg`](./c2.jpg)

Now let's separate two words that often get mixed up: training and inference. The model is made of billions of numbers. We call them weights. Think of them as knobs. Training is the process that sets those knobs. Inference is using the finished model. It is what happens every time you chat with it. During training, the model reads an example and tries to guess the next word. Then its guess is compared with the correct word. The difference is the error. That error travels backward through the whole model. And every knob turns a tiny bit, in the direction that makes the error smaller. This repeats over billions of examples. Little by little, the knobs settle into useful positions. During inference, on the other hand, the knobs are frozen. While you chat, the model learns nothing. Its weights do not change. What does change is temporary data. For example, the numbers flowing through the model while it reads your sentence. We call them activations. A notebook also changes. It is called the K V cache, and it is where the model keeps what it has already read. A picture helps. The weights are the machine. The activations are the electricity running through it right now. This difference matters a lot when you want to make a model faster. Quantization stores each weight with fewer digits, like rounding a number. The machine then takes less memory and is read faster. Compressing the K V cache makes the conversation's notebook smaller. And a faster kernel is a small graphics card program that does the same calculation, with less waste. These are three different levers. And each one needs its own test, to check that the model still answers correctly.

## Key Takeaways

- A chat request moves through a fixed pipeline: text -> tokens -> embeddings -> transformer layers -> logits -> probabilities -> sampled token -> text.
- Tokens are integer IDs. Embeddings turn each ID into a vector of learned meaning scores.
- Logits are raw next-token scores. Softmax normalizes them into probabilities that sum to 1.
- Training adjusts weights with prediction error. Inference freezes weights and only temporary state changes: activations, attention scores, and KV cache.

## Core Formula / Rule

```text
text -> token IDs -> vectors -> transformer(x) -> logits -> softmax -> sample -> append token -> repeat
```

## Where It Breaks / Real-World Limit

The pipeline is simple at a high level, but each stage has different memory, compute, and correctness constraints. Do not optimize them as if they were one uniform blob.

## Self-Check Questions

**Q1:** What is the difference between training and inference?

- **A.** Training adjusts weights using prediction error; inference freezes weights and uses temporary activations plus KV cache.
- **B.** Training happens every time a user presses Enter.
- **C.** Inference permanently rewrites the model after every answer.

<details><summary>Show Answer</summary>

**Answer:** A. Training updates weights through loss and gradients. Inference reuses those frozen weights; only per-request state changes.

</details>

**Q2:** What does softmax do in the pipeline?

- **A.** It turns raw next-token logits into probabilities that sum to 1.
- **B.** It compresses model weights to 4 bits.
- **C.** It tokenizes punctuation into word pieces.

<details><summary>Show Answer</summary>

**Answer:** A. Softmax normalizes raw scores. Sampling then chooses one token from that probability distribution.

</details>

