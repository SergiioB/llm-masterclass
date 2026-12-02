# AI 3. Attention & Context: How Words Look Back

> **Queries, keys, values, the KV notebook, and why long context gets expensive**

- **Length:** 2 slow-paced clips (3.7 min total)
- **Interactive Hub (with live captions, labs & progress):** [`../../index.html`](../../index.html)

## Clips & Full Transcripts

### Part 1: Attention as questions, indexes, and answers (118s)
- **Video:** [`c1.mp4`](./c1.mp4) · **Captions:** [`c1.vtt`](./c1.vtt) · **Poster:** [`c1.jpg`](./c1.jpg)

Attention sounds mysterious, but the idea is simple. It is a system for looking up information. For each token, the model prepares three lists of numbers. The first is the query. It is the question this token is asking, for example: who are we talking about? The second is the key. It is like the label on an index card, saying what each token can offer. The third is the value. It is the information handed over when the query and the key match. Let's take an example with this sentence: the cat sat on the mat because it was soft. When the model reaches the word it, it asks: what was soft? Its query is compared with the keys of all the earlier words. With cat. With mat. And with the others. To compare, it multiplies the numbers of the query by those of the key, one by one, and adds up the results. That calculation is called a dot product. A high score means: pay more attention to that word. The scores are turned into percentages that add up to one hundred. And the final information is a blend of the values, mixed by those percentages. In this sentence, it should look mostly at mat, because a mat can be soft, and a cat fits less well. The model does not do one lookup, but several at once. We call each one a head. One head may focus on grammar. Another, on who is being talked about. Another, on position or formatting. Attention is not magic understanding. It is a learned way to move useful information from the earlier words to the current word.

### Part 2: Why long context fills the notebook (104s)
- **Video:** [`c2.mp4`](./c2.mp4) · **Captions:** [`c2.vtt`](./c2.vtt) · **Poster:** [`c2.jpg`](./c2.jpg)

Attention also explains why long conversations are expensive. Without any trick, every new word would force the model to recompute the keys and values of the whole conversation, from the beginning. To avoid that, the model stores the keys and values of every word in the graphics card's memory. That store is called the K V cache. It is like a notebook. Thanks to the notebook, writing is fast. But the notebook grows with every word. Ten thousand tokens need ten thousand sets of notes. Two hundred fifty-six thousand tokens need two hundred fifty-six thousand sets of notes. And that is in every layer and in every attention head. Memory grows at roughly the same pace as the conversation. Twice the text, twice the notebook. The calculation tells a different story. In the simplest version of attention, every word is compared with all the words before it. If you double the conversation, the comparisons do not double. They multiply by four. Real programs use tricks to cut that cost. For example, looking only at a window of recent words, or only at some of them. They help a lot, but something is always given up. A long conversation is not free. It is a budget decision. That is why, in the second part of the course, the notebook is the second memory wall. The first one is the model's weights.

## Key Takeaways

- Attention uses three learned vectors per token: query (the question), key (the index card), and value (the information copied forward).
- A query-key dot product produces attention scores; normalized scores blend value vectors.
- The KV cache stores earlier keys and values so the engine does not recompute the whole conversation for every new token.
- KV memory grows roughly linearly with context length, while naive full-attention comparisons grow quadratically.

## Core Formula / Rule

```text
attention(Q,K,V) = softmax(Q K^T / sqrt(d)) V    |    KV memory ~ tokens x layers x heads x dims
```

## Where It Breaks / Real-World Limit

Long context is a budget choice. Flash, sliding-window, sparse, and hybrid attention reduce cost, but they do not make memory or compute free.

## Self-Check Questions

**Q1:** Why does the KV cache exist?

- **A.** It stores earlier key/value vectors so each new token can look back without recomputing the whole prompt.
- **B.** It stores the model's training dataset on disk.
- **C.** It replaces attention with a lookup table.

<details><summary>Show Answer</summary>

**Answer:** A. The cache is a per-request notebook of attention keys and values. It speeds decode but consumes VRAM.

</details>

**Q2:** If you double naive full-attention context length, what happens to possible token comparisons?

- **A.** They stay flat.
- **B.** They roughly double.
- **C.** They roughly quadruple because every token can compare with every earlier token.

<details><summary>Show Answer</summary>

**Answer:** C. Naive full attention scales as O(N^2): 2N tokens create about 4x as many pair comparisons as N tokens.

</details>

