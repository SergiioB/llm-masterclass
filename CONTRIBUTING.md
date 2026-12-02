# Contributing to LLM Masterclass

Thank you for helping improve this resource! This document explains how to contribute effectively.

## 🎯 Most Needed Contributions

### 1. Content Verification (Highest Priority)

All sections are built from video transcripts, but nuances can be lost in summarization. The most valuable thing you can do:

1. Open `karpathy.html` or `julia.html`
2. Pick a section that interests you
3. Watch the corresponding video segment
4. Compare what the instructor said vs. what we wrote
5. If anything is off, [open an issue](../../issues/new) or submit a PR

**What to look for:**
- ❌ Incorrect quotes — Did we misquote the instructor?
- ❌ Missing context — Did we skip an important caveat they mentioned?
- ❌ Wrong emphasis — Did we over-explain a minor point and under-explain a major one?
- ❌ Fabricated details — Did we add something the instructor never said?

### 2. New Educator Sections

Know a great LLM educator we haven't covered? Add their lectures:

1. Download the transcript (e.g., via `yt-dlp --write-auto-sub`)
2. Extract key concepts with timestamps
3. Build HTML sections following the existing pattern
4. Add direct quotes — this is non-negotiable, no fabrication
5. Submit a PR

### 3. Interactive Demo Improvements

The Karpathy page has 21 interactive demos. Help improve them:

- Fix bugs in existing demos
- Add new demos for concepts that lack them
- Improve mobile touch support
- Add keyboard accessibility

### 4. Translations

The document is currently English-only. If you'd like to translate sections:

- Create `index.{lang}.html` (e.g., `index.es.html`)
- Keep the same CSS/JS structure
- Translate the content paragraphs (keep code/technical terms as-is)
- Submit a PR

---

## 📐 HTML Patterns

### Section Structure

```html
<div class="sec" id="uniqueId">
  <span class="sec-num">N</span>
  <h3>Section Title</h3>
  <p>Explanation with <mark>key terms highlighted</mark>...</p>
  
  <!-- Callout boxes -->
  <div class="co co-succ"><div class="co-i">💡</div><div class="co-t">
    <strong>Tip</strong>Helpful advice here
  </div></div>
  
  <!-- Info panel -->
  <div class="info"><h3>Details</h3>
    <p>Deeper explanation...</p>
  </div>
  
  <!-- Card grid -->
  <div class="cdg">
    <div class="cd"><h4>Card Title</h4><p>Card content</p></div>
  </div>
</div>
```

### Callout Types

| Class | Color | Use For |
|-------|-------|---------|
| `co-quote` | Teal | Direct quotes from the instructor |
| `co-info` | Purple | Additional context or background |
| `co-succ` | Green | Practical tips |
| `co-warn` | Yellow | Common misconceptions |
| `co-danger` | Red | Critical warnings |

### Interactive Demo Pattern

```html
<div class="pnl">
  <div class="pnl-t">Demo Title</div>
  <div class="pnl-c">
    <input type="range" min="0" max="100" value="50" 
           oninput="demoFunction(this.value)">
    <div id="demoOutput" class="ia">Results appear here</div>
  </div>
</div>
```

---

## ✅ PR Checklist

Before submitting a pull request:

- [ ] Content is sourced from actual video transcripts (not general knowledge)
- [ ] Direct quotes use the `co-quote` callout style
- [ ] No external dependencies added (must work offline)
- [ ] JS syntax is valid (`node --check` passes)
- [ ] HTML renders correctly in Chrome and Firefox
- [ ] Mobile layout doesn't break
- [ ] No `alert()`, `prompt()`, or `confirm()` calls

---

## 🧪 Testing

```bash
# Verify JS syntax
sed -n '/<script>/,/<\/script>/p' karpathy.html | sed '1d;$d' > /tmp/test.js
node --check /tmp/test.js

# Open in browser
open karpathy.html    # macOS
start karpathy.html   # Windows
xdg-open karpathy.html # Linux
```

---

## 📜 Content Guidelines

- **Zero math required** — explain with analogies and visuals
- **Direct quotes** — when citing the instructor, use their exact words
- **Attribute everything** — link to the source video
- **Be honest** — if something is simplified, say so
- **No fabrication** — if you're unsure what the instructor said, re-watch the video

---

*This project aims to be the most accurate condensed reference for LLM education. Your contributions make that possible.*
