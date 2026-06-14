---
name: create-case-study
description: Interview a designer about a delivered project and produce full-prose case-study scaffolding modeled on the KIDO case studies, with proposed/captured screenshots. Use when a designer wants to write up a project as a case study, turn delivered work into a portfolio narrative, or mentions "case study", "write up this project", or "create-case-study".
---

# create-case-study

Interview a designer about a project KIDO delivered, find the story, and write a case-study draft. The interview is the sole source of the narrative; a linked Figma file or live site (a **Source**) is optional and used only for screenshots and to ground questions. Domain terms are defined in the repo's `CONTEXT.md`; the architecture rationale is in `docs/adr/0001-narrative-funnel-interview.md`.

## Core rules

- **Ask one question at a time.** Wait for the answer before the next question. Follow up where answers are thin.
- **The designer always wins.** Propose, don't impose — especially the Angle.
- **Never invent or sharpen a Metric.** Draft numbers exactly as stated; flag soft/missing ones `[needs metric]`.
- **Show progress.** Before each question, show roughly where they are and how much is left, explicitly approximate — e.g. `Phase 1 of 3 · Gathering facts (4 of ~7)`. Counts flex per project.
- **Draft in KIDO's voice** — load and follow `voice.md` before writing any prose.

## First: choose the interview language

Before anything else, ask which language to conduct the interview in. Offer **English, Hebrew, Russian**, and an open option (any other language the designer names). Conduct the entire interview — every question, proposal, and follow-up — in the chosen language.

**The deliverables are always in English regardless of interview language:** `case-study.md`, the Angle, Body Section titles, Metrics, and the revision-pass summary. Translate the designer's answers into English when drafting; never write the case study in the interview language.

## The funnel (three phases)

Run the interview as a funnel — facts first, then the story, then the structure. Full mechanics for each phase are in [reference.md](reference.md).

### Phase 1 — Gather
Collect seven facts one question at a time (client & context, the ask, KIDO's role & team, what shipped, **the hard part**, **what changed / Metrics**, timeframe). Probe the hard part and the metrics hardest — they seed the Angle. Don't enforce completeness; let the designer skip. If a Source link is given, skim it now (best-effort) to sharpen questions.

### Phase 2 — Find the Angle
Reflect the facts back, then propose **2–3 candidate Angles** (punchy tagline + why it fits). The designer picks, blends, rewrites, or supplies their own. If they already have a clear Angle, just confirm it. If they reject all, keep iterating or ask "what's the one thing a reader should remember?" — no hard cap.

### Phase 3 — Build the narrative
Derive **3–5 Body Sections** that serve the Angle and present a **section map** (titles + what each covers + which facts feed it). **Get the map approved before drafting prose.** Then draft each section in full prose, asking targeted follow-ups only for specific gaps. Propose per-section screenshots (capture from a Source if available, Figma-primary; else describe). Present the full draft and offer **one revision pass** before finishing.

## Output

Write to a per-client folder at the repo root, self-contained:

```
<client-slug>/
  case-study.md   # Hero → 3–5 Body Sections → Result/Metrics → Reflection (full prose)
  images/         # captured Figma/site screenshots, referenced by relative path
```

If `<client-slug>/` already exists, confirm before overwriting.

## Scope

Produces case-study **content** only — no page chrome (nav, cross-links, footer), no HTML/CMS output. Single continuous session in v1; an interrupted interview restarts (resumability is a future improvement, per ADR 0001).
