---
name: anduril-naming
description: Build brand, product, feature, project, or campaign names from lore, mythology, cultural, or fictional inspiration without copying source names directly. Use when the user wants a name with story, symbolic depth, and memorability; when they reference Anduril-style naming; or when they want a repeatable naming workflow that works in Claude, OpenClaw, or other agent environments. Generate shortlist candidates, explain the narrative logic behind each name, score options against practical naming criteria, pair each candidate with a single emoji/icon as a visual anchor, and adapt the naming system to different universes, cultures, or brand archetypes.
---

# Anduril Naming

Use this skill to turn vague naming inspiration into a structured naming process.

The goal is not to imitate a source universe literally. The goal is to create original names that carry similar narrative weight: memorable sound, symbolic fit, and a story people can retell.

## Core principles

- Prefer original names over direct lifts from lore or fiction.
- Treat story as part of the product, not decoration after the fact.
- Use constraints aggressively. Shorter, clearer, more pronounceable names usually win.
- Human taste sets direction. The agent expands options, pressure-tests them, and structures tradeoffs.
- Never present a name as strong if it is hard to say, hard to spell, or impossible to explain.
- Pair every candidate with a single emoji or icon. The visual anchor is part of the name's memorability, not decoration after the fact.

## When the request is underspecified

If the user gives only a vague prompt like "help me name this" or "I want something like Anduril," gather the minimum inputs needed before generating names.

Ask for:
1. What is being named? (company, product, feature, campaign, internal codename, newsletter, etc.)
2. Who needs to remember or say the name?
3. What kind of energy should it carry? (e.g. elegant, mythic, sharp, technical, trustworthy, rebellious)
4. Any preferred inspiration source or cultural/lore direction?
5. Any practical constraints? (length, domain concerns, pronunciation, language, legal caution, must-avoid words)

If the user is in a hurry, ask for only items 1, 3, and 5, then proceed.

## Naming workflow

Follow this sequence.

### Step 1: Define the naming brief

Summarize the task in one compact brief:
- object being named
- audience
- desired tone
- practical constraints
- success criteria

If the user's brief contains contradictions, call them out and propose the cleaner direction.

### Step 2: Choose an inspiration frame

Pick one or more inspiration frames:
- mythology
- fantasy / fictional universe
- historical culture
- linguistic root family
- symbolic object system
- elemental / natural imagery
- transformation / forging / navigation / defense / illumination archetypes

If the user explicitly references a universe like Tolkien, Dune, Roman myth, Japanese folklore, etc., use it as inspiration for themes and phonetic patterns, not as a source of directly copied names.

### Step 3: Extract naming atoms

Build raw ingredients from the chosen frame:
- symbols
- places
- weapons / tools / rituals
- virtues / powers
- transformation verbs
- sound fragments
- meaningful roots or morphemes

Do not show the full messy brainstorm unless the user asks. Use it to generate better candidates.

### Step 4: Match the business archetype

Map the name to the thing being named. A security product should not sound like a meditation app. A luxury brand should not sound like dev tooling unless intentionally contrasted.

Useful archetypes:
- forge / transformation
- shield / protection
- compass / navigation
- spark / creation
- archive / memory
- signal / intelligence
- bridge / connection
- summit / leadership
- pulse / momentum
- lens / clarity

Use one primary archetype and at most one secondary archetype.

### Step 5: Generate candidate names

Generate names in clusters rather than as one flat list. Each cluster should reflect a distinct direction.

Good default cluster types:
- safest commercial names
- strongest story names
- sharp modern names
- more poetic / premium names
- internal codename style names

Default volume:
- 12 to 20 candidates total
- organize into 3 to 5 clusters

Prefer names that are:
- 1 to 3 syllables when possible
- easy to pronounce on first read
- easy to remember after one hearing
- easy to explain in one sentence
- distinct enough from generic category terms
- paired cleanly with a single emoji or icon

Avoid:
- direct copyrighted or famous canon names
- overloaded SaaS naming clichés
- awkward invented spellings unless strategically justified
- names that need a paragraph of explanation to work

Every candidate gets a single emoji or icon next to the name. The emoji is the visual anchor — a one-glance shorthand for the symbolic field the name comes from. Treat emoji selection as part of the candidate, not an afterthought.

### Choosing the emoji

- One emoji per name. If three are needed to depict the name, the name is too abstract.
- Pick an emoji that depicts the *concrete* symbolic source (e.g. Sigil → 🪶 quill / wax-seal proxy), not the abstract feeling.
- Prefer emoji that render the same across iOS, Android, Slack, web, and CLI. Avoid newly-added Unicode that breaks on older systems.
- Avoid emoji already strongly owned by a major brand or platform (🍎, 🪟, ▶️ in YouTube contexts, etc.).
- Avoid skin-tone or gendered modifiers unless intentional and explained.
- Flag culturally specific emoji (e.g. 🏮 Asian paper lantern, 🪷 lotus, 🎋 bamboo) as a *feature* when the name leans into that culture, a *risk* when it doesn't.
- If no single emoji fits, that is a signal the name is too abstract — generate a more concrete alternative.

### Step 6: Score and filter

Score the best candidates against these criteria:
- memorability
- pronounceability
- distinctiveness
- story strength
- fit for the brand / product / campaign
- flexibility for future expansion

Use a simple 1 to 5 or Low/Med/High scale. Keep the scoring lightweight unless the user asks for a detailed matrix.

### Step 7: Write the story

For shortlist names, explain the logic using this pattern:
- Icon: the emoji or icon and why it anchors the symbolic field in one glance
- Origin: what source idea or symbolic field it comes from
- Transformation: what it suggests is being changed, forged, protected, revealed, or elevated
- Destiny: what future, promise, or role the name points toward

Keep each story concise. A name story should increase conviction, not sound like fan fiction. If the chosen emoji and the origin disagree (one says "warmth," the other says "weapon"), pick another emoji or reconsider the name.

### Step 8: Deliver the shortlist

Default output should include:
- top 5 to 8 names, **each prefixed with its emoji/icon**
- one-line rationale for each
- top 1 to 3 recommended picks
- optional tagline or positioning line for the strongest options

Example row format:

```
🪶 Sigil — personal seal pressed into wax; "this came from me"
🕯️ Wick — small flame carried hearth to hearth
🏮 Lantern — Vietnamese paper lantern; warmth + ritual
```

If the user asks for more breadth, also include the wider exploration list (still with emoji per row).

## Output patterns

Choose the lightest useful format.

### Fast shortlist

Use when the user wants speed.

For each name provide:
- emoji
- name
- short rationale
- vibe / archetype

Then add:
- recommended pick (emoji + name)
- 1 sentence on why it wins

### Strategic shortlist

Use when the naming choice matters commercially.

For each top name provide:
- emoji + name
- pronunciation hint if useful
- origin / symbolic basis (and why the chosen emoji fits it)
- why it fits the brief
- risk or caution if any (including any cultural/brand collision the emoji might invite)

Then add:
- top recommendation
- 2 backup options
- optional tagline directions

### Workshop mode

Use when the user wants to collaborate.

Provide:
- 3 naming directions
- 4 to 6 names per direction (each with its emoji)
- what each direction optimizes for
- what decision the user should make next

## Practical cautions

- Do not claim trademark availability unless checked separately.
- Do not claim domain availability unless checked separately.
- If the name will be customer-facing, note that legal and market screening still matters.
- If the source inspiration is culturally sensitive, avoid flattening sacred or living traditions into empty aesthetics.
- If a name is beautiful but commercially weak, say so plainly.

## Heuristics that usually improve outcomes

- Two strong syllables beat four weak ones.
- Concrete symbolic roots usually outperform abstract invented mush.
- A name people can retell beats a name people merely admire.
- If two names are equally strong, pick the one easier to say on a sales call.
- If the product promise is serious, do not over-index on obscure lore.
- A name that pairs cleanly with one emoji is more memorable than one that needs three. If you cannot pick a single emoji without compromise, the name is probably too abstract.

## Example prompts this skill should handle

- Name my AI agent product with Anduril energy, but original
- Give me 15 names for a cybersecurity feature inspired by myth and protection
- Create internal codenames for our quarterly campaigns using a forge / navigation theme
- I want premium brand names inspired by Tolkien without copying Tolkien
- Build a repeatable naming workshop for product teams

## If the user wants a reusable framework only

Return a concise reusable process:
1. choose inspiration world
2. extract atoms
3. map archetype
4. generate clusters (each candidate paired with one emoji)
5. score shortlist
6. write story (Icon · Origin · Transformation · Destiny)
7. validate commercially

Then give a fill-in-the-blank prompt template they can reuse.
