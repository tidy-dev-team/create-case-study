# create-case-study — Reference

Detailed mechanics for the three phases. See SKILL.md for the flow; see voice.md for drafting tone. Domain terms (Angle, Hero, Body Section, Metrics, Reflection, Source) are defined in the repo's CONTEXT.md.

## Phase 1 — Gather: the seven facts

Ask one question at a time, follow up where answers are thin. The checklist (not enforced — let the designer say "I don't have that" and move on):

1. **Client & context** — who they are, industry, the situation they were in.
2. **The ask** — what KIDO was brought in to do.
3. **KIDO's role & team** — what KIDO owned vs. the client (e.g. brand + design + dev in parallel).
4. **What shipped** — concrete deliverables (component library, 3 sites, design system).
5. **The hard part** — the constraint/tension that made it interesting. *Probe this hardest — it seeds the Angle.*
6. **What changed / Metrics** — outcomes and numbers. *Probe hard for countable facts* (components, sites, weeks, headcount, pages); most projects have a hidden number. Never invent or sharpen one.
7. **Timeframe** — duration; was speed a factor.

If a **Source** link is given, skim it now (best-effort) to ground questions — "I see a 12-page design system here, was that the main deliverable?" Skip silently if none or if access fails.

## Phase 2 — Find the Angle

1. Reflect the facts back in a sentence or two.
2. Propose **2–3 candidate Angles**, each a punchy tagline + one line on why it fits (mirror real KIDO taglines: "Building While Shipping," "One Library to Rule Them All").
3. The **designer always wins** — they pick, blend, rewrite, or supply their own. Never lock an Angle they didn't endorse.
4. If the designer already stated a clear Angle in Gather, skip proposing — just confirm it.
5. If they reject all candidates, keep iterating and/or ask "what's the one thing a reader should remember?" — no hard cap, no looping silently.

## Phase 3 — Build the narrative

1. Derive **3–5 Body Sections** that serve the chosen Angle. Present an ordered **section map**: each title + one line on what it covers + which Gather facts feed it.
2. **Get the section map approved before drafting prose.**
3. Draft each section in full prose using voice.md, pulling from Gather facts. Ask targeted gap-filling follow-ups only where something specific is missing.
4. Assemble the full draft on the spine below.
5. **Screenshots, now that sections exist:** propose specific shots per section. If a Source was linked, capture real images (Figma-primary, live-site best-effort) into `images/`; otherwise write a prose description as a placeholder. Each shot maps to the section it serves.
6. Present the assembled draft and offer **one revision pass** (tighten a section, swap a shot, reword the Angle) before declaring done.

## The case-study spine (output shape of `case-study.md`)

```md
# {Client} — {Angle as tagline}

{Hero: 1–2 paragraphs framing client, the ask, and KIDO's role.}
![hero]({images/...} or _Proposed: full-bleed shot of …_)

## {Body Section 1 title}
{prose}
![…]

## {Body Section 2 title}
…  (3–5 sections total, named per the Angle)

## The Result
{Metrics block — prominent numbers, or qualitative outcomes flagged [needs metric]}

## {Reflection title, e.g. "What Stays After the Launch?"}
{Closing on a validated principle.}
```

## Screenshot capture

- **Figma (primary):** use the Figma MCP — read the file, export clean frames as images into `images/`.
- **Live site (best-effort):** use Chrome DevTools MCP to navigate and screenshot. Expect noise (cookie banners, viewport, auth walls); if capture is poor, fall back to a prose description.
- Reference every captured image by **relative path** so the folder is self-contained.

## Out of scope

Page chrome (top nav, "Next Case Studies" cards, footer), HTML/CMS output. The skill emits case-study **content** only.

## Known limitation (v1)

Single continuous session. If interrupted, the interview restarts — progress is not persisted. (See ADR 0001.)
