# Workflow Quick Reference

**Model:** Contractor (you direct, Claude orchestrates)

---

## The Loop

```
Your instruction
    ↓
[PLAN] (if multi-file or unclear) → Show plan → Your approval
    ↓
[EXECUTE] Implement, verify, done
    ↓
[REPORT] Summary + what's ready
    ↓
Repeat
```

---

## I Ask You When

- **Design forks:** "Option A (fast) vs. Option B (robust). Which?"
- **Code ambiguity:** "Spec unclear on X. Assume Y?"
- **Replication edge case:** "Just missed tolerance. Investigate?"
- **Scope question:** "Also refactor Y while here, or focus on X?"

---

## I Just Execute When

- Code fix is obvious (bug, pattern application)
- Verification (tolerance checks, tests, compilation)
- Documentation (logs, commits)
- Plotting (per established standards)
- Deployment (after you approve, I ship automatically)

---

## Quality Gates (No Exceptions)

| Score | Action |
|-------|--------|
| >= 80 | Ready to commit |
| < 80  | Fix blocking issues |

---

## Non-Negotiables (Customize These)

<!-- Defaults set 2026-12-12 from this repo's own invariants; change any line. -->

- **Paths:** relative to the repository root, everywhere (R, LaTeX, Python). No absolute paths, no `~` expansion — `content-invariants.md` INV-10.
- **Seeds:** `set.seed(N)` once at the top of an R script, before any stochastic code; never inside loops or functions (INV-9). Record the seed in the script header.
- **Figures:** project theme on every plot, transparent background for Beamer figures, 300 DPI for raster output (INV-11, INV-12).
- **Palette:** the colors in `Preambles/header.tex` and `Quarto/theme-template.scss` (`primary-blue`, `primary-gold`, `highlight-yellow`, `light-bg`, `jet`, `positive`, `negative`, `neutral`, `hi-*`). Add a color to both or to neither (INV-1).
- **Tolerances:** point estimates 1e-6, standard errors 1e-4, coverage rates ±0.01 — `quality-gates.md`.

---

## Preferences

<!-- Fill in as you discover your working style -->

**Visual:** figures follow the palette and figure standards above; every plot is looked at before it goes into a deck or a paper.
**Reporting:** concise bullets and tables first; detail on request.
**Session logs:** Always (post-plan, incremental, end-of-session)
**Replication:** strict — a near-miss against the tolerances is flagged and investigated, not waved through.

---

## Exploration Mode

For experimental work, use the **Fast-Track** workflow:
- Work in `explorations/` folder
- 60/100 quality threshold (vs. 80/100 for production)
- No plan needed — just a research value check (2 min)
- See `.claude/rules/exploration-fast-track.md`

---

## Next Step

You provide task → I plan (if needed) → Your approval → Execute → Done.
