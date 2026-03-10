# DeAI

You asked ChatGPT to write something. It came back sounding like this:

> In today's rapidly evolving digital landscape, this groundbreaking tool serves as a testament to the transformative power of AI, nestled at the intersection of innovation and creativity. Let's dive in!

Everyone can tell. DeAI is a [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that catches 39 documented AI writing patterns and rewrites text so it doesn't read like a chatbot wrote it.

---

## See it in action

**Before:**
> Great question! Here is an essay on this topic. I hope this helps!
>
> AI-assisted coding serves as an enduring testament to the transformative potential of large language models, marking a pivotal moment in the evolution of software development. In today's rapidly evolving technological landscape, these groundbreaking tools -- nestled at the intersection of research and practice -- are reshaping how engineers ideate, iterate, and deliver.

**After:**
> AI coding assistants can make you faster at the boring parts. Not everything. Definitely not architecture.
>
> They're great at boilerplate: config files, test scaffolding, repetitive refactors. They're also great at sounding right while being wrong. I've accepted suggestions that compiled, passed lint, and still missed the point because I stopped paying attention.

Same meaning, fewer tells.

---

## Setup

You need [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed.

```bash
git clone https://github.com/jacobdiaz/DeAi.git ~/.claude/skills/deai
```

Claude Code picks up skills from `~/.claude/skills/` automatically. Next time you open it, `/deai` will be there.

To update later:

```bash
cd ~/.claude/skills/deai && git pull
```

---

## Usage

In Claude Code:

```
/deai

[paste your text here]
```

It scans for patterns, rewrites, runs a self-critique ("what still sounds AI?"), then gives you a cleaned version.

### Modes

| Command | What it does | Good for |
|---------|-------------|----------|
| `/deai` | Full rewrite with two-pass audit | Most AI-generated text |
| `/deai light` | Fixes obvious AI words and filler, keeps your structure | Text that's almost there |
| `/deai heavy` | Tears it down and rebuilds with actual voice | Text that says nothing in many words |

### Files

Point it at a file instead of pasting:

```
/deai my-blog-post.md
```

Or a directory:

```
/deai content/**/*.md
```

---

## What it catches

39 patterns across six categories.

### The obvious ones

| Pattern | Example | Fix |
|---------|---------|-----|
| AI vocabulary | "Additionally... delve... testament... landscape" | Normal words |
| Promotional fluff | "nestled in the breathtaking region" | Say what it is |
| Chatbot leftovers | "I hope this helps! Let me know if..." | Delete |
| Filler phrases | "In order to", "Due to the fact that" | "To", "Because" |
| Sycophancy | "Great question! You're absolutely right!" | Just answer |

### The ones people miss

| Pattern | Example | Why it's a tell |
|---------|---------|----------------|
| "Let's" constructions | "Let's dive in", "Let's explore this" | Nobody writes "let's" in published text |
| Sentence-initial adverbs | "Interestingly,", "Notably," | Sounds like a book report |
| "In today's world" openers | "In today's rapidly evolving landscape..." | Empty throat-clearing |
| Colon-heavy openers | "Here's the thing:", "The reality is:" | One is fine, three is a tell |
| Mirror conclusions | Closing paragraph restates the intro | Real endings add something |
| Hook questions | "Have you ever wondered...?" | Rhetorical engagement bait |
| Modern AI vocab | "nuanced", "robust", "leverage", "ecosystem" | Next-generation tells |

### Document-level patterns

These survive even when individual sentences are clean:

- Uniform paragraph length -- every paragraph is 3-5 sentences, no variation
- Formulaic transitions -- "Moving on to...", "Turning our attention to..."
- Symmetric arguments -- every pro gets exactly one con, unnaturally balanced
- Summary paragraphs -- a recap of everything the reader just read

<details>
<summary>Full list of all 39</summary>

**Content (1-6):** Significance inflation, notability name-dropping, superficial -ing analyses, promotional language, vague attributions, formulaic challenges

**Language (7-12):** AI vocabulary, copula avoidance ("serves as" instead of "is"), negative parallelisms, rule of three, synonym cycling, false ranges

**Style (13-18):** Em dash overuse, boldface overuse, inline-header lists, title case headings, emojis as decoration, curly quotes

**Communication (19-21):** Chatbot artifacts, knowledge-cutoff disclaimers, sycophantic tone

**Filler (22-24):** Filler phrases, excessive hedging, generic positive conclusions

**Modern LLM (25-35):** "Let's" constructions, colon-heavy openers, sentence-initial adverbs, "in today's world" openers, hook questions, mirror conclusions, "And." fragments, modern AI vocabulary, throat-clearing insertions, perfectly balanced constructions, summary paragraphs

**Structural (36-39):** Uniform paragraph length, one-point-per-paragraph, formulaic transitions, symmetric arguments

</details>

---

## Register awareness

A blog post and a research paper need different editing. DeAI detects the genre:

- Blog/essay -- aggressive rewrite, adds personality
- Formal report -- strips fluff, keeps professional structure
- Academic paper -- preserves conventions, removes AI tells only
- Technical docs -- keeps domain terms, kills filler
- Email -- cuts sycophancy, gets to the point
- Marketing -- keeps persuasion, loses empty superlatives

It won't touch technical terms used correctly. "Robust" in an engineering spec means something specific and stays. "Robust" as vague praise in a blog post goes.

---

## How it works

Two-pass process. First pass rewrites the text, fixing detected patterns. Then a self-critique step asks "what still sounds AI-generated?" and flags remaining tells. Second pass fixes whatever the critique found.

The first rewrite often introduces its own subtle patterns (Claude is still an AI doing the rewriting). The second pass catches those.

---

## Pattern sources

Patterns 1-24 come from [Wikipedia's "Signs of AI writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), maintained by [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup) -- based on thousands of real instances documented by Wikipedia editors.

Patterns 25-39 cover tells from Claude, GPT-4, and Gemini outputs observed from 2024 onward that the Wikipedia list doesn't include yet.

---

## Versions

- **3.0.0** -- Register detection, 3 calibration modes, 15 new modern LLM patterns, structural pattern detection, technical content preservation, file/batch processing
- **2.2.0** -- Forked from humanizer. Added two-pass audit system

## License

MIT
