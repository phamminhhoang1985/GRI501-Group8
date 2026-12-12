---
description: Audit a member's draft proposal against the 8 GRI501 rubric criteria (100 points)
argument-hint: <path to draft> [member folder]
---

Audit the draft: $ARGUMENTS

1. **Load context.** Read `docs/rubrics.md`, `CLAUDE.md`, and the member's `members/<name>/outline.md`. Identify the member from the path; if unclear, ask.
2. **Collect verified sources.** List the entries in `members/<name>/papers/` (`.bib` files, PDFs, summaries).
3. **Score each criterion** (estimate the level Excellent / Very good / Good / Pass / Unsatisfactory and the points):
   1. Research Induction (/10) — context, problem, gap, goals.
   2. Literature review (/10) — count the **distinct cited works that match a verified source** in `papers/`. ≥ 10 verified = Excellent-eligible; 7–9 = Very good; 5–6 = Good/Pass; < 5 = Unsatisfactory. List cited works that are NOT in `papers/` as **unverified**.
   3. Methodology (/15) — clear, appropriate, logical; ABC framework stated (knowledge-/solution-seeking, strategy, A/B/C trade-off).
   4. Proposed solution (/25) — solution mapped to gaps, architecture diagram, technologies/tools with justification.
   5. Expected results (/10) — measurable results and deliverables.
   6. Project plan (/10) — stages, Gantt chart (as a figure), feasibility and risks.
   7. Evaluation plan (/10) — evaluation method, specific criteria (performance, stability, usability, requirements), baseline, threats to validity.
   8. Presentation (/10) — formal language, figures/tables, references, MSE template structure, and whether the member keeps a Google Doc **version log**.
4. **Check structure.** Cover page + sections 1–7 of the MSE template (see `CLAUDE.md` section 2).
5. **Check SMART objectives.** One main objective + 2–3 specific ones; each Specific, Measurable, Achievable, Relevant, Time-bound.
6. **Check numbers.** Flag any reported number that is not a known `DoAn` baseline (see `CLAUDE.md` section 5) or not backed by a measurement file the member provided. Targets must be phrased as targets in Expected Results / Evaluation Plan.
7. **Check scope boundaries.** Flag content that belongs to another of the five members (see the table in `CLAUDE.md` section 1).
8. **Output a report** with:
   - a table: criterion | max | estimated level | estimated points | what is missing | concrete fix;
   - total estimated score;
   - verified citation count vs. unverified citations;
   - top 5 fixes in priority order.
   Save it as `members/<name>/drafts/<draft-name>_rubric_audit.md`.
9. **Remind** the member to copy the revised sections into their Google Doc and update the version log (Workshop rounds 2.3 / 3.2 / 4.2).

Do not rewrite the draft yourself unless the member asks; the audit gives fixes.
