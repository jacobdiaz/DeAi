# DeAI

A Claude Code skill that removes signs of AI-generated writing from text, making it sound more natural and human.

## Installation

### Recommended (clone directly into Claude Code skills directory)

```bash
mkdir -p ~/.claude/skills
git clone <repo-url> ~/.claude/skills/deai
```

### Manual install/update (only the skill file)

```bash
mkdir -p ~/.claude/skills/deai
cp SKILL.md ~/.claude/skills/deai/
```

## Usage

In Claude Code, invoke the skill:

```
/deai

[paste your text here]
```

You can also specify a mode:

```
/deai light    -- quick cleanup of obvious tells
/deai heavy    -- full rewrite for voice and structure
/deai          -- standard mode (default)
```

Or point it at files:

```
/deai content/blog-post.md
/deai src/docs/**/*.md
```

## What's new in v3.0.0

- **Register detection**: Identifies genre (blog, academic, technical, email, marketing) and calibrates the rewrite accordingly
- **Three calibration modes**: Light (quick cleanup), Standard (full rewrite), Heavy (complete overhaul with structural audit)
- **15 new patterns** (25-39): Modern post-2024 LLM tells from Claude, GPT-4+, and Gemini
- **Structural pattern detection**: Document-level tells like uniform paragraph length, formulaic transitions, symmetric arguments
- **Technical content preservation**: Won't dumb down domain-specific terms used correctly
- **File/batch processing**: Can process single files or scan entire directories

## Overview

Based on [Wikipedia's "Signs of AI writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) guide (maintained by WikiProject AI Cleanup) plus modern post-2024 LLM pattern observations. The skill includes a final "obviously AI generated" audit pass and a second rewrite to catch lingering AI-isms.

### Key Insight from Wikipedia

> "LLMs use statistical algorithms to guess what should come next. The result tends toward the most statistically likely result that applies to the widest variety of cases."

## 39 Patterns Detected

### Content Patterns (1-6)

| # | Pattern | Example tell |
|---|---------|-------------|
| 1 | **Significance inflation** | "marking a pivotal moment in the evolution of..." |
| 2 | **Notability name-dropping** | "cited in NYT, BBC, FT, and The Hindu" |
| 3 | **Superficial -ing analyses** | "symbolizing... reflecting... showcasing..." |
| 4 | **Promotional language** | "nestled within the breathtaking region" |
| 5 | **Vague attributions** | "Experts believe it plays a crucial role" |
| 6 | **Formulaic challenges** | "Despite challenges... continues to thrive" |

### Language Patterns (7-12)

| # | Pattern | Example tell |
|---|---------|-------------|
| 7 | **AI vocabulary** | "Additionally... testament... landscape... showcasing" |
| 8 | **Copula avoidance** | "serves as... features... boasts" |
| 9 | **Negative parallelisms** | "It's not just X, it's Y" |
| 10 | **Rule of three** | "innovation, inspiration, and insights" |
| 11 | **Synonym cycling** | "protagonist... main character... central figure... hero" |
| 12 | **False ranges** | "from the Big Bang to dark matter" |

### Style Patterns (13-18)

| # | Pattern | Example tell |
|---|---------|-------------|
| 13 | **Em dash overuse** | Three em dashes in one paragraph |
| 14 | **Boldface overuse** | "**OKRs**, **KPIs**, **BMC**" |
| 15 | **Inline-header lists** | "**Performance:** Performance improved" |
| 16 | **Title Case Headings** | "Strategic Negotiations And Partnerships" |
| 17 | **Emojis** | Decorating bullet points with emojis |
| 18 | **Curly quotes** | Typographic quotes instead of straight |

### Communication Patterns (19-21)

| # | Pattern | Example tell |
|---|---------|-------------|
| 19 | **Chatbot artifacts** | "I hope this helps! Let me know if..." |
| 20 | **Cutoff disclaimers** | "While details are limited in available sources..." |
| 21 | **Sycophantic tone** | "Great question! You're absolutely right!" |

### Filler and Hedging (22-24)

| # | Pattern | Example tell |
|---|---------|-------------|
| 22 | **Filler phrases** | "In order to", "Due to the fact that" |
| 23 | **Excessive hedging** | "could potentially possibly" |
| 24 | **Generic conclusions** | "The future looks bright" |

### Modern LLM Patterns (25-35)

| # | Pattern | Example tell |
|---|---------|-------------|
| 25 | **"Let's" constructions** | "Let's dive in", "Let's explore" |
| 26 | **Colon-heavy openers** | "Here's the thing:", "The reality is:" |
| 27 | **Sentence-initial adverbs** | "Interestingly,", "Notably,", "Ultimately," |
| 28 | **"In today's world" openers** | "In today's rapidly evolving digital landscape" |
| 29 | **Hook questions** | "Have you ever wondered...?" |
| 30 | **Mirror conclusions** | Closing paragraph restates the intro |
| 31 | **"And." fragments** | "And under budget. And with zero bugs." |
| 32 | **Modern AI vocabulary** | "nuanced", "robust", "leverage", "ecosystem" |
| 33 | **Throat-clearing insertions** | "It's worth noting", "It bears mentioning" |
| 34 | **Perfectly balanced constructions** | "On one hand... on the other hand" |
| 35 | **Summary paragraphs** | Recapping everything just said before closing |

### Structural Patterns (36-39)

| # | Pattern | Example tell |
|---|---------|-------------|
| 36 | **Uniform paragraph length** | Every paragraph is 3-5 sentences |
| 37 | **One-point-per-paragraph** | Each paragraph makes exactly one point, moves on |
| 38 | **Formulaic transitions** | "Moving on to...", "Turning our attention to..." |
| 39 | **Symmetric arguments** | Every pro gets exactly one con |

## Calibration Modes

| Mode | What it does | Best for |
|------|-------------|----------|
| **Light** | Fixes obvious AI vocab, chatbot artifacts, filler. Keeps original structure. | Text that's almost there |
| **Standard** | Full pattern scan, restructuring, two-pass audit. | Typical AI text |
| **Heavy** | Complete rewrite for voice, structure, and content quality. | Text that reads like AI wrote a press release about nothing |

## Register Awareness

The skill detects the text's genre before rewriting. A blog post gets different treatment than a research paper.

| Register | Approach |
|----------|----------|
| Casual blog | Aggressive cleanup, add personality |
| Formal report | Remove inflation but keep structured format |
| Academic paper | Preserve conventions, remove AI tells |
| Technical docs | Keep domain terms, strip filler |
| Email | Strip sycophancy, keep it brief |
| Marketing | Earn the persuasion, remove empty superlatives |

## Full Example

**Before (AI-sounding):**
> Great question! Here is an essay on this topic. I hope this helps!
>
> AI-assisted coding serves as an enduring testament to the transformative potential of large language models, marking a pivotal moment in the evolution of software development...

**After (Humanized):**
> AI coding assistants can make you faster at the boring parts. Not everything. Definitely not architecture.
>
> They're great at boilerplate: config files, test scaffolding, repetitive refactors. They're also great at sounding right while being wrong. I've accepted suggestions that compiled, passed lint, and still missed the point because I stopped paying attention.
>
> People I talk to tend to land in two camps. Some use it like autocomplete for chores and review every line. Others disable it after it keeps suggesting patterns they don't want. Both feel reasonable.
>
> The productivity metrics are slippery. GitHub can say Copilot users "accept 30% of suggestions," but acceptance isn't correctness, and correctness isn't value. If you don't have tests, you're basically guessing.

## References

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) - Primary source for patterns 1-24
- [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup) - Maintaining organization
- Patterns 25-39 based on observations of modern LLM outputs (2024-2026)

## Version History

- **3.0.0** - Major update: register detection, 3 calibration modes (light/standard/heavy), 15 new modern LLM patterns (25-39), structural/compositional pattern detection, technical content preservation, file/batch processing support
- **2.2.0** - Forked from humanizer. Added final "obviously AI generated" audit + second-pass rewrite prompts

## License

MIT
