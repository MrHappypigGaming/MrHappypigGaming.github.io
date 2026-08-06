# EDF UAV Record Attempt — engineering log

Chirpy (Jekyll) blog on GitHub Pages. Deployed by `.github/workflows/pages-deploy.yml`
on every push to `main`. Site: <https://MrHappypigGaming.github.io>

This file documents how posts are written so future entries stay consistent.

## Post files

One post per file, in `_posts/`, named:

```
_posts/YYYY-MM-DD-title.md
```

- Date prefix is mandatory — Jekyll uses it to order and route the post.
- `title` in the filename is lowercase, hyphen-separated, no punctuation.
  e.g. `_posts/2026-08-06-the-cg-problem.md`
- A post dated in the future will not build. Keep the filename date and the
  `date:` field consistent.

## Front matter

```yaml
---
title: "The CG Problem: an aft-duct layout that won't fly"
date: 2026-08-06 12:00:00 +0800
categories: [Design, Structures]
tags: [cg, balance, layout, propulsion]
math: true
description: One-line summary used in listings and SEO.
---
```

Rules:

- **`title`** — quoted. Sentence case. A colon-separated subtitle is fine and
  preferred when the headline alone is vague.
- **`date`** — always timezone `+0800` (Asia/Singapore, matching `_config.yml`).
  Full `YYYY-MM-DD HH:MM:SS +0800` form.
- **`categories`** — max two, ordered broad → narrow. Draw from the recurring
  set below; only add a new category when a genuinely new work area starts.
- **`tags`** — lowercase, specific, the concrete nouns of the post (`cg`,
  `duct`, `inlet`, `lipo`). Tags are for cross-cutting search; categories are
  for structure. Don't duplicate a category as a tag.
- **`math: true`** — **only** when the post actually contains equations. Omit
  it otherwise; it loads MathJax and costs page weight for nothing.
- **`description`** — optional but preferred: one sentence, no markdown.

## Recurring categories

| Category | Scope |
|---|---|
| `Design` | Layout, configuration, CAD, integration decisions |
| `Aero` | Duct and inlet aerodynamics, drag budgets, airfoils |
| `Structures` | Airframe, carbon layup, loads, mass and CG |
| `Propulsion` | Fan, motor, ESC, battery, thrust and power |
| `Testing` | Bench runs, instrumentation, flight test, results |

## Writing style

- **First person.** "I moved the inlet aft," not "the inlet was moved aft"
  when I made the call. Passive voice only for things that happened to the
  design, not decisions I took.
- **First principles.** Derive the number. State the governing equation, then
  the values that go into it, then the result. No rules of thumb presented as
  conclusions — if a heuristic is used, say it's a heuristic.
- **Quantitative.** Every claim about the aircraft carries a number and a unit.
  Prefer a table of parameters over prose describing them.
- **Concise engineering prose.** Short declaratives. No throat-clearing intro,
  no motivational filler, no summary paragraph restating the post.
- **Honest about dead ends.** Failed approaches and the reason they failed are
  the point of the log. Record what's still unknown or blocked explicitly.

## Structure of a typical post

1. **State of the design** — parameters as a table, so the post is self-contained.
2. **The problem** — what broke, with the equation and the numbers.
3. **The physics, plainly** — the mechanism in words, no maths.
4. **The options** — each with its cost and its risk.
5. **Next** — concrete actions, and anything still blocked.

Not every post needs all five, but keep the order.

## Maths

`math: true` enables LaTeX via MathJax:

- Inline: `$...$`
- Display: `$$...$$` on its own lines, blank line either side.

Define every symbol on first use. Prefer one display equation followed by the
substituted numbers over a chain of algebra.

## Local preview

```bash
bundle install
bundle exec jekyll serve
```

Serves at <http://127.0.0.1:4000>. The CI build additionally runs `htmlproofer`,
so broken internal links fail the deploy — check links before pushing.
