# DeAI

You asked ChatGPT to write something. It came back sounding like this:

> In today's rapidly evolving digital landscape, this groundbreaking tool serves as a testament to the transformative power of AI, nestled at the intersection of innovation and creativity. Let's dive in!

You know it's AI. Your readers know it's AI. Your boss knows it's AI.

**DeAI fixes that.** It's a skill for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that scans your text for 39 known AI writing patterns and rewrites it to sound like a person actually wrote it.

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

Same ideas. Sounds like a human wrote it.

---

## Setup (takes about 30 seconds)

You need [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed. If you already have it, you're one command away.

**Open your terminal and paste this:**

```bash
git clone https://github.com/jacobdiaz/DeAi.git ~/.claude/skills/deai
```

That's it. You're done.

> **What just happened?** Claude Code looks for skills in `~/.claude/skills/`. That command downloaded DeAI directly into the right folder. Next time you open Claude Code, it'll be available.

### Updating later

When there's a new version, just pull the latest:

```bash
cd ~/.claude/skills/deai && git pull
```

---

## How to use it

Open Claude Code and type:

```
/deai

[paste your text here]
```

DeAI will scan for AI patterns, rewrite the text, do a self-critique pass ("what still sounds AI?"), then give you a final clean version.

### Three modes

Pick how aggressive you want the rewrite to be:

| | Command | What it does | Use when... |
|-|---------|-------------|-------------|
| **Light** | `/deai light` | Quick fix -- removes the obvious AI words and filler, keeps your structure | Your text is 90% there, just has some tells |
| **Standard** | `/deai` | Full rewrite with a two-pass audit | The default. Handles most AI-generated text |
| **Heavy** | `/deai heavy` | Tears it down and rebuilds it with actual voice and personality | It reads like a press release about nothing |

### Works on files too

Instead of pasting text, point it at a file:

```
/deai my-blog-post.md
```

Or a whole folder of docs:

```
/deai content/**/*.md
```

---

## What it catches

DeAI detects 39 patterns across six categories. Here are the ones you'll see most often:

### The classics (everyone knows these)

| Pattern | You've seen this | Fix |
|---------|-----------------|-----|
| **AI vocabulary** | "Additionally... delve... testament... landscape" | Use normal words |
| **Promotional fluff** | "nestled in the breathtaking region" | Say what it is, plainly |
| **Chatbot leftovers** | "I hope this helps! Let me know if..." | Delete entirely |
| **Filler phrases** | "In order to", "Due to the fact that" | "To", "Because" |
| **Sycophancy** | "Great question! You're absolutely right!" | Just answer the question |

### The sneaky ones (most people miss these)

| Pattern | You've seen this | Why it's a tell |
|---------|-----------------|----------------|
| **"Let's" constructions** | "Let's dive in", "Let's explore this" | Nobody writes "let's" in a blog post |
| **Sentence-initial adverbs** | "Interestingly,", "Notably,", "Ultimately," | Sounds like a book report |
| **"In today's world" openers** | "In today's rapidly evolving landscape..." | Empty throat-clearing |
| **Colon-heavy openers** | "Here's the thing:", "The reality is:" | One is fine. Three is AI |
| **Mirror conclusions** | Closing paragraph restates the intro | Real writers end with something new |
| **Hook questions** | "Have you ever wondered...?" | Rhetorical engagement bait |
| **Modern AI vocab** | "nuanced", "robust", "leverage", "ecosystem" | The new generation of tells |

### Document-level tells (survive even when sentences are clean)

| Pattern | What it looks like |
|---------|--------------------|
| **Uniform paragraph length** | Every paragraph is 3-5 sentences. No short ones, no long ones. |
| **Formulaic transitions** | "Moving on to...", "Turning our attention to...", "With that in mind..." |
| **Symmetric arguments** | Every pro gets exactly one con. Perfectly balanced. Unnaturally balanced. |
| **Summary paragraphs** | A paragraph near the end that recaps everything you just read |

### All 39 patterns

<details>
<summary>Click to see the full list</summary>

**Content (1-6):** Significance inflation, notability name-dropping, superficial -ing analyses, promotional language, vague attributions, formulaic challenges

**Language (7-12):** AI vocabulary, copula avoidance ("serves as" instead of "is"), negative parallelisms, rule of three, synonym cycling, false ranges

**Style (13-18):** Em dash overuse, boldface overuse, inline-header lists, title case headings, emojis as decoration, curly quotes

**Communication (19-21):** Chatbot artifacts, knowledge-cutoff disclaimers, sycophantic tone

**Filler (22-24):** Filler phrases, excessive hedging, generic positive conclusions

**Modern LLM (25-35):** "Let's" constructions, colon-heavy openers, sentence-initial adverbs, "in today's world" openers, hook questions, mirror conclusions, "And." fragments, modern AI vocabulary, throat-clearing insertions, perfectly balanced constructions, summary paragraphs

**Structural (36-39):** Uniform paragraph length, one-point-per-paragraph, formulaic transitions, symmetric arguments

</details>

---

## It adapts to what you're writing

A blog post and a research paper need different kinds of editing. DeAI detects the genre and adjusts:

| If your text is a... | DeAI will... |
|---------------------|-------------|
| Blog post or essay | Rewrite aggressively, add personality and voice |
| Formal report | Strip the fluff but keep the professional structure |
| Academic paper | Preserve conventions, just remove the AI tells |
| Technical docs | Keep the domain terms, kill the filler |
| Email | Cut the sycophancy, get to the point |
| Marketing copy | Keep the persuasion, lose the empty superlatives |

It also won't dumb down technical terms that are used correctly. "Robust" in an engineering spec means something specific -- DeAI won't touch it. "Robust" as vague praise in a blog post? Gone.

---

## How it works under the hood

DeAI runs a two-pass process:

1. **First pass** -- Rewrites the text, fixing all detected patterns
2. **Self-critique** -- Asks "what still makes this sound AI-generated?" and identifies remaining tells
3. **Second pass** -- Fixes whatever the critique found

This catches things that a single pass would miss. The first rewrite often introduces its own subtle AI patterns (because Claude is, after all, an AI doing the rewriting). The second pass cleans those up.

---

## Where the patterns come from

The first 24 patterns come from [Wikipedia's "Signs of AI writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) page, maintained by [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup). These are based on thousands of real instances of AI text found and documented by Wikipedia editors.

Patterns 25-39 are based on observations of modern LLM outputs (Claude, GPT-4, Gemini) from 2024 onward, as the models developed new tells that the original Wikipedia list doesn't cover yet.

---

## Version history

- **3.0.0** -- Register detection, 3 calibration modes, 15 new modern LLM patterns, structural pattern detection, technical content preservation, file/batch processing
- **2.2.0** -- Forked from humanizer. Added two-pass audit system

## License

MIT
