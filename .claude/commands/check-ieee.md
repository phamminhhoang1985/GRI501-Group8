---
description: Check IEEE formatting and academic prose rules in a member's draft
argument-hint: <path to draft>
---

Check IEEE formatting in: $ARGUMENTS

Read the draft and check each rule below. Report each finding with line number (or quoted text), the problem, and the suggested correction.

1. **Citations**
   - In-text citations are IEEE numbered: `[1]`, `[2], [3]`, `[2–4]`.
   - No APA/Harvard forms such as "(Author, 2020)", "Author et al. (2020)" used as a citation, or footnotes used as citations.
   - References are numbered in order of first appearance and formatted IEEE, e.g. `[1] A. Author and B. Author, "Title," in Proc. Conf., City, Year, pp. x–y.`
   - Every in-text number exists in the reference list and every reference is cited.
   - Reused figures, tables, code and datasets are cited.
   - Any `[CITATION NEEDED]` placeholders are listed.
2. **Prose**
   - Sections are written in complete paragraphs; list bullet-heavy sections that should be rewritten as prose (research questions and scope lists are acceptable exceptions).
   - Formal technical language; consistent terminology (clone Type-1/2/3/4, Tier 1/Tier 2, risk levels).
3. **Tables**
   - Caption **above** the table; label uppercase with Roman numeral (`TABLE I`, `TABLE II` …), title in uppercase.
   - Numbered consecutively and referenced in the text.
4. **Figures**
   - Caption **below** the figure; `Fig. 1.` followed by a sentence-case description; source stated if reused.
   - Numbered consecutively and referenced in the text ("as shown in Fig. 1").
5. **Structure**
   - Cover page (title, supervisor, group, name + student ID, Hanoi, 2026) and sections 1–7 of the MSE template.
   - Long code listings moved to an appendix.
6. **Final layout readiness** (Workshop 4.1)
   - Ready for IEEE journal style, **single column** (`[journal, 12pt, onecolumn]`), LaTeX or Word.
   - Note anything that would break conversion (manual numbering, pasted images without captions, non-Zotero citations).

Output: a checklist table (rule | status OK/Issue | findings), then the list of fixes in order of appearance. Save it as `<draft-path without .md>_ieee_check.md` next to the draft. Do not edit the draft unless asked.

If the draft is a `.docx` or PDF, extract its text first and mention that layout details (caption placement, fonts) may not be fully visible in extracted text.
