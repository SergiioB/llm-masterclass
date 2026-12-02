# Contributing

Thank you for helping. The most useful contributions:

1. **Something unclear.** Name the lesson and the step (or the time in the video) and say what was hard to follow.
2. **A quote that does not fit.** Each lesson's "What Karpathy and Turc say" section links to a lecture moment. If the moment does not support the explanation, open an issue with the lesson and the link.
3. **A mistake.** A wrong number, a wrong claim, a broken link or caption.
4. **A missing moment.** A lecture moment that explains a lesson well. Give the video link with the time (`&t=…s`) and the exact words.

Please open an issue first. The videos, captions and course page are generated from scripts, so fixes are made there and published again; edits made directly to `course/` would be overwritten.

## Checking the site locally

```bash
git clone https://github.com/SergiioB/llm-masterclass.git
cd llm-masterclass
python3 -m http.server 8000   # then open http://localhost:8000
```

Opening `course/index.html` straight from disk also works.
