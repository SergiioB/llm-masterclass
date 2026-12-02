# AI 5. Serving: What Happens After You Press Enter

> **The client, API server, prefill, first-token latency, decode loop, streaming, and batching**

- **Length:** 2 slow-paced clips (2.8 min total)
- **Interactive Hub (with live captions, labs & progress):** [`../../index.html`](../../index.html)

## Clips & Full Transcripts

### Part 1: The serving path after you press Enter (83s)
- **Video:** [`c1.mp4`](./c1.mp4) · **Captions:** [`c1.vtt`](./c1.vtt) · **Poster:** [`c1.jpg`](./c1.jpg)

Now press Enter in a real chat app. First, the app packs up your message, the earlier conversation, the chosen model, and a few settings. All of that travels together in one request. A program on the server checks it, puts it in the format the model expects, cuts it into tokens, and places it in a waiting line. Then the graphics card reads your whole message at once. This reading phase is called prefill. When it finishes, it fills the notebook and produces the first word of the answer. The time you wait until you see that first word has a name: time to first token. After reading, the writing phase begins. It is called decoding. At every step, the model reads its weights, checks the notebook, picks a word, sends it to you, and writes it down in the notebook. And then it starts again. Writing speed is measured in tokens per second. Reading and writing are two different speeds. A system can read fast and write slowly, or the other way around. Serving well means watching both. And also memory, stability, and how long a conversation it accepts.

### Part 2: Batching many users without hiding latency (86s)
- **Video:** [`c2.mp4`](./c2.mp4) · **Captions:** [`c2.vtt`](./c2.vtt) · **Poster:** [`c2.jpg`](./c2.jpg)

When it writes for a single person, the graphics card spends almost all its time waiting. It waits for the weights to arrive from memory. Its calculation units sit nearly idle. Grouping several users attacks that waste. If eight people need a word at the same time, the server reads the weights only once, and uses them for all eight. That gets more total work done per second, because the same data feeds more calculation. But grouping is not free. Requests arrive at different times. Some are long, others short. And they finish at different times. The server has to decide: do I wait to gather more people, or do I start now? Waiting improves the total work, but each person waits longer. Also, every user needs their own notebook. More users means less free memory for long conversations. One technique helps a lot: let whoever finishes leave, and let new people join, at every step, without stopping the others. The right group size depends on the goal. Do you want the most total work for many people? Or the shortest wait for just one? Those are two different goals, with different settings.

## Key Takeaways

- Serving starts before the GPU: client request -> API validation -> chat template -> tokenizer -> scheduler queue.
- Prefill processes the prompt and builds the initial KV cache. TTFT measures the wait for the first visible token.
- Decode generates one token at a time, streams it back, and appends it to the KV cache. Tokens/sec measures this phase separately.
- Batching shares weight fetches across users, raising throughput but adding scheduling and memory trade-offs.

## Core Formula / Rule

```text
user wait = queue time + prefill/TTFT + generated_tokens / decode_tokens_per_sec
```

## Where It Breaks / Real-World Limit

Maximum throughput and minimum single-user latency are different targets. Tune and report them separately.

## Self-Check Questions

**Q1:** What does TTFT measure?

- **A.** The waiting time until the first visible answer token after the request starts.
- **B.** The total number of tokens in the model.
- **C.** The time needed to download the model weights.

<details><summary>Show Answer</summary>

**Answer:** A. TTFT is first-token latency. Decode tokens/sec starts after that first token.

</details>

**Q2:** Why can batching increase throughput?

- **A.** The same weight fetch can feed arithmetic for several users instead of one.
- **B.** It removes the need for a KV cache.
- **C.** It makes every prompt shorter.

<details><summary>Show Answer</summary>

**Answer:** A. Decode is often memory-limited for one user. Sharing weight bytes across rows uses the GPU math units more fully.

</details>

