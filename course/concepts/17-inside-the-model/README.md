# AI 2. Inside the Model: Vectors and Layers

> **Embeddings as points in space, dot products, the residual stream, attention and feed-forward blocks**

- **Length:** 2 slow-paced clips (5.4 min total)
- **Interactive Hub (with live captions, labs & progress):** [`../../index.html`](../../index.html)

## Clips & Full Transcripts

### Part 1: Embeddings: words become points in space (196s)
- **Video:** [`c1.mp4`](./c1.mp4) · **Captions:** [`c1.vtt`](./c1.vtt) · **Poster:** [`c1.jpg`](./c1.jpg)

Let's go very slowly. Step by step, we are going to build the space where meaning lives. A token has an ID number. For example, twelve oh eight for the word cat. But that number is only a label, like a membership number. A table swaps that label for a list of learned numbers. We call that list a vector. To see a vector, imagine a room. We will use its numbers as directions for moving around inside it. The first number says how far to walk to the right. The second number says how far to go up. The third number says how far to come toward you. Follow all three directions and you reach one exact point in the room. That point is the word cat. Now draw an arrow from the center of the room to that point. That arrow is the same vector. Point and arrow are two ways of seeing the same thing. Let's place a second word: dog. It has its own three numbers. Cat and dog end up very close. Why? Because during training they appeared in similar sentences. If we add more words, neighborhoods appear. Animals over here. Cities over there. Actions in another corner. At the start of training, all the points are placed at random. Every training step nudges them a tiny bit. And little by little, the neighborhoods form. Directions have meaning too. The arrow from man to woman points almost the same way as the arrow from king to queen. But how does the model know whether two arrows point the same way? It does a very simple calculation. It multiplies the matching numbers, one by one, and then adds them up. That calculation is called a dot product. In the room, it measures how far one arrow reaches along the other. It is like the shadow of one arrow on the other. If the arrows point the same way, the result is large. If they form a right angle, it is zero. And if they point in opposite directions, it is negative. If we also remove the effect of how long the arrows are, we are left with a pure measure of direction. It goes from minus one to plus one. It is called cosine similarity. Now, an honest warning. Real models do not use three numbers per word. They use about four thousand. We cannot draw four thousand directions. So this room is like a shadow of the real space. It keeps part of the shape, and loses another part. Even so, the idea is the same. From here on, the model never sees words again. It only moves points inside this space. Every layer of the model reads these points and pushes them a little. That way, each word moves closer to what it means in its sentence.

### Part 2: Inside one transformer layer (130s)
- **Video:** [`c2.mp4`](./c2.mp4) · **Captions:** [`c2.vtt`](./c2.vtt) · **Poster:** [`c2.jpg`](./c2.jpg)

Now let's open a single layer of the model and follow one token as it passes through. Imagine that each token travels in its own lane, from the bottom of the model to the top. That lane is called the residual stream. Each block of the model reads what is in the lane, calculates something, and adds its result back into the lane. Nothing earlier is ever erased. The small changes pile up. First, a normalization step adjusts the size of the numbers, so they do not grow too big or shrink too small. Then attention lets this token collect information from the lanes of the earlier words. That result is added to its lane. Next comes a small calculator for each token. It is called the feed-forward network. First it widens the list of numbers, about three or four times. Then it goes through a filter that lets some signals pass and switches others off. And at the end it narrows the list again. You can picture that wide part as thousands of small detectors. Each one switches on when it recognizes something it learned during training. That is one full layer. Normalize, look back, add. Then normalize, transform, add. A large model stacks dozens of these layers. And each layer has its own weights. The first layers usually handle spelling and nearby grammar. The last ones build more abstract ideas and prepare the next word. At the very top, the final list of the last token is compared with one row for every word in the vocabulary. That gives a score for every possible word. And here is the key to speed. To write each new word, the model has to read all its weights from memory. That is why the size of the weights and the speed of the memory matter so much.

## Key Takeaways

- A token ID is only a name. The embedding table maps each ID to a learned vector of a few thousand numbers.
- A vector is a point or an arrow in a high-dimensional space. Words used in similar ways end up near each other, and some directions carry meaning.
- The dot product (multiply matching coordinates, then add) measures alignment. Divided by both lengths it becomes cosine similarity, from -1 to +1.
- Each token rides a residual stream. Every block reads it, computes a change, and adds that change back: x + attention(norm(x)), then + feed-forward(norm(h)).
- Decode reads every weight for every new token, so bytes per weight and memory bandwidth set a hard speed ceiling.

## Core Formula / Rule

```text
cos(a, b) = (a . b) / (|a| |b|)
h = x + Attention(Norm(x));  x' = h + FFN(Norm(h))
ceiling tok/s <= bandwidth / bytes read per token
```

## Where It Breaks / Real-World Limit

The 3D pictures are projections of a space with thousands of dimensions, and real embeddings overlap and mix meanings. Layer roles (spelling early, abstract features late) are tendencies observed in research, not fixed rules.

## Self-Check Questions

**Q1:** Two token vectors point in almost the same direction. What is their cosine similarity close to?

- **A.** +1
- **B.** 0
- **C.** -1

<details><summary>Show Answer</summary>

**Answer:** A. Same direction gives cosine near +1. Perpendicular gives 0. Opposite gives -1.

</details>

**Q2:** What does a transformer block do to the residual stream?

- **A.** It reads the vector, computes a change, and adds the change back.
- **B.** It deletes the vector and writes a new one from scratch.
- **C.** It converts the vector back into text.

<details><summary>Show Answer</summary>

**Answer:** A. Blocks are additive: x becomes x + delta. Small changes accumulate layer by layer.

</details>

**Q3:** A dense 27B model is stored at 4 bits per weight on a 608 GB/s card. What is the bandwidth-only decode ceiling?

- **A.** About 45 tokens per second
- **B.** About 450 tokens per second
- **C.** About 4.5 tokens per second

<details><summary>Show Answer</summary>

**Answer:** A. 27B x 0.5 byte = 13.5 GB read per token. 608 / 13.5 = about 45. Real speed is lower once KV reads and overheads count.

</details>

