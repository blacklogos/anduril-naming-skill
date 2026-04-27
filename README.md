# anduril-naming-skill

A reusable agent skill for naming brands, products, features, campaigns, and internal projects with symbolic depth and practical commercial judgment.

Inspired by the "Anduril" naming conversation: short, memorable, story-rich names with a repeatable workflow rather than random brainstorming.

## What it does

- turns vague naming inspiration into a structured naming brief
- uses mythology, lore, cultural, or symbolic inspiration without copying canon names directly
- generates clustered name directions instead of flat random lists
- scores names for memorability, pronounceability, distinctiveness, and story strength
- explains shortlist candidates with an Origin → Transformation → Destiny narrative
- works as a portable skill for Claude and OpenClaw-style agent environments

## Files

- `SKILL.md` — main skill definition
- `references/prompt-template.md` — reusable prompt templates for direct use
- `anduril-naming-skill.skill` — packaged skill artifact

## Use cases

- brand naming
- product naming
- feature naming
- campaign naming
- internal codenames
- naming workshops

## Installation

### Claude / compatible skill loaders
Import the packaged file:

- `anduril-naming-skill.skill`

Or copy the folder into your skills directory if your environment supports unpacked skills.

### OpenClaw
Place the skill folder in your local skills path or adapt `SKILL.md` into your preferred skill repository structure.

## Prompt starter

See `references/prompt-template.md`.

## Notes

This skill does **not** check trademark or domain availability. Do legal/commercial screening separately before finalizing a customer-facing name.
