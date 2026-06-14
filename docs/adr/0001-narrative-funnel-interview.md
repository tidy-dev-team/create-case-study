# Interview as a narrative funnel, not section-by-section slot-filling

The `create-case-study` skill interviews a designer in three phases — **Gather** (collect a checklist of ~7 facts: client/context, the ask, KIDO's role, what shipped, the hard part, what changed/metrics, timeframe), **Find the Angle** (reflect the facts back and propose 2–3 candidate Angles for the designer to pick or override), then **Build the narrative** (derive and name 3–5 Body Sections to serve the chosen Angle, get the section map approved, then draft full prose). We chose this over the obvious linear pass (ask about each output section in order and fill it in) because the value of a KIDO case study is its bespoke Angle, and you cannot find the Angle until the facts are on the table — deferring the section structure until *after* the Angle is discovered is what lets the Body Sections be per-project rather than a generic Challenge/Solution/Results template.

## Consequences

- **The interview is the sole source of the narrative.** A linked Source (Figma file or live site) is supporting-only: it grounds the questions during Gather and supplies screenshots, but never originates the Angle or the Metrics. A case study can be produced with no Source at all.
- **The skill never invents or sharpens a Metric.** Numbers are drafted as the designer stated them; soft or missing numbers are flagged `[needs metric]` rather than fabricated or hardened.
- **The phase structure enables an approximate progress indicator.** Because the funnel has named phases with countable steps inside (facts gathered of ~7, sections of N), the skill can show the designer roughly where they are and how much is left (e.g. "Phase 1 of 3 · Gathering facts"), explicitly approximate since counts flex per project.
- **Switching to a linear interview later is a rewrite**, not a tweak — the funnel shapes the whole skill.

## Known limitations (v1)

- **Single continuous session.** The interview is long (Gather + Angle iteration + section-by-section drafting + revision pass); if interrupted it restarts. Persisting progress for resumability is a deliberate future improvement.
