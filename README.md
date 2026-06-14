# Case Studies

A workspace for writing KIDO case studies, with an agentic Claude Code skill that interviews a designer about a delivered project and produces a full-prose case-study draft — modeled on the published case studies at [wearekido.com/case-studies](https://wearekido.com/case-studies/).

Each finished case study lives in its own folder at the repo root (`appsflyer/`, `gcc/`, …), so this repo doubles as the collection and the tool that builds it.

## What the skill does

`create-case-study` runs a guided interview as a **funnel** — it gathers the facts, helps you find the *story* (the **Angle**), then builds a custom narrative around it. The interview is the source of the story; a Figma file or live site is optional and used only for screenshots and to sharpen the questions.

You end up with a self-contained draft:

```
<client-slug>/
  case-study.md   # Hero → 3–5 body sections → Result/Metrics → Reflection (full prose)
  images/         # screenshots captured from Figma / the live site
```

## How to use it

1. **Open Claude Code in this repo:**
   ```bash
   cd case-studies
   claude
   ```

2. **Start the skill** — type:
   ```
   /create-case-study
   ```
   (Or just ask: "let's write up the AppsFlyer project as a case study.")

3. **Pick the interview language.** The skill first asks which language to talk in — English, Hebrew, Russian, or another you name. The conversation runs in that language; the final case study is always written in **English**.

4. **Answer the questions, one at a time.** The skill walks three phases and shows your approximate progress (e.g. `Phase 1 of 3 · Gathering facts`):
   - **Gather** — what the project was: the client, the ask, KIDO's role, what shipped, *the hard part*, what changed (and any numbers), the timeframe.
   - **Find the Angle** — the skill proposes 2–3 candidate angles (punchy taglines). You pick, blend, rewrite, or supply your own. You always have the final say.
   - **Build the narrative** — it proposes a section map for your approval, then drafts each section in full prose in KIDO's voice, asking follow-ups only where it's missing something.

5. **Provide a Source if you have one (optional).** Paste a Figma file URL or a live site URL when asked. The skill uses it to propose and capture screenshots per section. No link is fine — it'll describe the shots to take instead.

6. **Review the draft.** The skill presents the assembled `case-study.md` and offers one revision pass — tighten a section, swap a screenshot, reword the Angle — before finishing.

## Screenshots

- **Figma (primary):** requires the Figma MCP server connected in Claude Code. Produces clean exported frames.
- **Live site (best-effort):** uses the Chrome DevTools MCP. Expect some noise (cookie banners, sizing); the skill falls back to describing the shot if capture is poor.

Both are optional. Without a Source, the draft lists the screenshots to take as descriptions.

## Good to know

- **Metrics are never invented.** Numbers are drafted exactly as you state them; anything soft or missing is flagged `[needs metric]` for you to confirm.
- **One sitting.** The interview runs start-to-finish; if interrupted it restarts (resumable sessions are a planned improvement). Set aside uninterrupted time.
- **Content only.** The skill produces case-study *content*, not page chrome (nav, footer, cross-links) or HTML.

## Repo layout

```
case-studies/
├── README.md                       # this file
├── CONTEXT.md                      # glossary of case-study terms (Angle, Hero, Metrics, …)
├── docs/adr/                       # architecture decisions (why the interview is a funnel)
├── .claude/skills/create-case-study/
│   ├── SKILL.md                    # the skill: rules + the three-phase funnel
│   ├── voice.md                    # KIDO writing voice, distilled from 6 published studies
│   └── reference.md                # detailed phase mechanics + the case-study template
└── <client-slug>/                  # one folder per finished case study (created by the skill)
```
