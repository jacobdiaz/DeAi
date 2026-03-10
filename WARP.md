# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## What this repo is
This repository is a **Claude Code skill** implemented entirely as Markdown.

The "runtime" artifact is `SKILL.md`: Claude Code reads the YAML frontmatter (metadata + allowed tools) and the prompt/instructions that follow.

`README.md` is for humans: installation, usage, and a compact overview of the patterns.

## Key files (and how they relate)
- `SKILL.md`
  - The actual skill definition.
  - Starts with YAML frontmatter (`---` ... `---`) containing `name`, `version`, `description`, and `allowed-tools`.
  - After the frontmatter is the editor prompt: the canonical, detailed pattern list with examples.
  - Contains 39 patterns organized into: Content (1-6), Language (7-12), Style (13-18), Communication (19-21), Filler/Hedging (22-24), Modern LLM (25-35), Structural (36-39).
  - Also contains: Register Detection, Calibration Modes (light/standard/heavy), Technical Content Preservation, File/Batch Processing instructions.
- `README.md`
  - Installation and usage instructions.
  - Contains a summarized "39 patterns" table and version history.

When changing behavior/content, treat `SKILL.md` as the source of truth, and update `README.md` to stay consistent.

## Common commands
### Install the skill into Claude Code
Recommended (clone directly into Claude Code skills directory):
```bash
mkdir -p ~/.claude/skills
git clone <repo-url> ~/.claude/skills/deai
```

Manual install/update (only the skill file):
```bash
mkdir -p ~/.claude/skills/deai
cp SKILL.md ~/.claude/skills/deai/
```

## How to "run" it (Claude Code)
Invoke the skill:
- `/deai` then paste text (standard mode)
- `/deai light` for quick cleanup
- `/deai heavy` for full rewrite
- `/deai path/to/file.md` for file processing

## Making changes safely
### Versioning (keep in sync)
- `SKILL.md` has a `version:` field in its YAML frontmatter.
- `README.md` has a "Version History" section.

If you bump the version, update both.

### Editing `SKILL.md`
- Preserve valid YAML frontmatter formatting and indentation.
- Keep the pattern numbering stable unless you're intentionally re-numbering (since the README table and examples reference the same numbering).
- Patterns 1-24 are Wikipedia-sourced; 25-35 are modern LLM observations; 36-39 are structural patterns.

### Documenting non-obvious fixes
If you change the prompt to handle a tricky failure mode (e.g., a repeated mis-edit or an unexpected tone shift), add a short note to `README.md`'s version history describing what was fixed and why.
