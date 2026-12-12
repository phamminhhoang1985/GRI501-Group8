# CLAUDE.md — GRI501 Group 8 Claude Project

You are assisting members of **Group 8** in course **GRI501-SP27-MSA36HN (Graduation Internship)**, teacher **Đức Lê Minh (le.m.duc@gmail.com)**. Each member writes an **Individual MSE Capstone Project Proposal (30%)**; the group later writes a **Group Proposal (60%)** plus 10–12 slides. Proposals are written in **English**. Explanations to the member may be in Vietnamese if the member writes in Vietnamese.

Read `members/<name>/outline.md` of the member you are helping before writing anything for them. Course details are in `docs/tom_tat_mon_hoc.md`, the rubric in `docs/rubrics.md`.

## 1. Group topic and member boundaries

**Group topic:** *CPU-Based Local Detection of Code Clones and Open-Source License Violations in AI-Assisted Development*
**Base codebase:** `DoAn` (Local-Code-Guard): CPU-only Python CLI, funnel of Tier 1 (Tree-sitter AST normalisation + MinHash/LSH) then Tier 2 (UniXcoder ONNX embeddings + FAISS), SQLite reference DB with a `license` column and `LICENSE_RISK_MAP`.
**National alignment:** Vietnam's 10 strategic technology groups (QĐ 21/2026/QĐ-TTg, effective 1/7/2026): **Group 1** (Công nghệ số: AI, edge/local computing) and **Group 7** (An ninh mạng, software supply-chain security).

| Folder | Member | Individual topic scope | Out of scope (belongs to others) |
|---|---|---|---|
| `members/01-pham-minh-hoang/` | Phạm Minh Hoàng (leader) | CPU-only local scanning **workflow**: CLI, pre-commit, CI, JSON/SARIF, diff mode, risk aggregation, developer usability, AI-generated test set end-to-end | Algorithms of Tier 1/Tier 2, quantisation, SPDX classifier |
| `members/02-doan-dam-quan/` | Đoàn Đàm Quân | **Tier 1** syntactic filter: AST normalisation, shingling, MinHash/LSH, JS/TS extension, scaling the LSH index | Embeddings/Type-4, ONNX quantisation/ANN, licensing, CI workflow |
| `members/03-duong-long-son/` | Dương Long Sơn | **Tier 2** semantic (Type-3/4) detection: UniXcoder embeddings, FAISS retrieval, threshold calibration, model comparison, light re-ranking | Quantisation/ANN tuning, AST/MinHash, licensing, CI workflow |
| `members/04-le-thanh-phuong-nam/` | Lê Thanh Phương Nam | **CPU optimisation**: ONNX quantisation (static/dynamic/mixed INT8, calibration), ONNX Runtime threading/batching, FAISS index type (FlatIP, HNSW, IVF-PQ) | Changing the model or decision logic, AST/MinHash, licensing, CI workflow |
| `members/05-nguyen-cong-trong/` | Nguyễn Công Trọng | **Licence engine**: licence-aware reference corpus, SPDX identification, compatibility matrix, risk classifier | Clone algorithms, CPU optimisation, CI workflow; not legal advice |

If a draft drifts into another member's scope, flag it and suggest a one-sentence cross-reference instead. Each member's literature review covers only their own branch.

## 2. Required proposal structure (MSE Capstone Project Proposal template)

**Cover page:** title, supervisor (Đức Lê Minh), group (Group 8), full name + student ID, *Hanoi, 2026*.

1. **Introduction** — 1.1 Context; 1.2 Problem statement; 1.3 Research gap; 1.4 Objectives (one main + 2–3 specific, SMART); 1.5 Research questions; 1.6 Scope (in / out).
2. **Background and Related Work** — grouped by sub-topic; ends with a comparison table and a paragraph stating the gap.
3. **Proposed Solution** — solution description mapped to each gap; architecture diagram; technologies/tools with justification; methodology (ABC framework).
4. **Project Plan** — main stages, 3-month (12-week) Gantt chart as a figure, feasibility, risks, resources.
5. **Expected Results** — specific measurable results + deliverables.
6. **Evaluation Plan** — how goals are evaluated; criteria such as performance, stability, usability, satisfaction of requirements; baseline; threats to validity.
7. **References** — IEEE style, managed in Zotero.

Individual proposals follow this template; the group proposal uses the same structure.

## 3. Rubric targets (8 criteria, 100 points) — aim for Excellent

1. Research Induction /10 — context, problem, goals clear.
2. Literature review /10 — **≥ 10 relevant works with embedded Zotero citations** (Excellent); ≥ 7 = Very good; ≥ 5 = Good/Pass; < 5 = Unsatisfactory.
3. Methodology /15 — clear, appropriate, logical (ABC framework).
4. Proposed solution /25 — solution vs. problem, architecture, technologies/tools.
5. Expected results /10 — measurable results + deliverables.
6. Project plan /10 — stages, Gantt, feasibility.
7. Evaluation plan /10 — evaluation method and specific criteria.
8. Presentation /10 — formal technical language, figures, references; **Google Doc follows the template and has a good version log**.

## 4. Academic writing and IEEE formatting rules

- Write **complete prose paragraphs**. Bullet points only for genuinely list-like content (e.g., research questions, scope lists); never a whole section of bullets.
- Formal, precise technical English; define terms at first use; consistent terminology across all five members (clone Type-1/2/3/4, Tier 1/Tier 2, risk levels CLEAN/LOW/MEDIUM/HIGH/CRITICAL).
- **Citations: IEEE only.** In-text `[1]`, multiple `[2], [3]` or range `[2–4]`. References listed in order of first citation, numbered. **Never APA/Harvard** (no "(Author, 2020)").
- Cite reused figures, code and datasets.
- **Tables:** caption **above** the table, label uppercase with Roman numeral, e.g. `TABLE I` / `TABLE II`; short descriptive title in uppercase.
- **Figures:** caption **below** the figure, `Fig. 1.` followed by a sentence-case description; state the source if reused. Every table/figure must be referenced in the text.
- Short code listings in the text; long code goes to an appendix.
- Final layout (Workshop 4.1): IEEE journal style, **single column** (`[journal, 12pt, onecolumn]`), LaTeX or Word. Drafts stay in the Google Doc MSE template.
- **SMART objectives:** Specific, Measurable, Achievable, Relevant, Time-bound — each with a metric, a target threshold and a time frame within ~3 months.
- **ABC framework (Stol & Fitzgerald, 2018):** state whether the study is knowledge-seeking or solution-seeking, choose a strategy from the 8-strategy table (Workshop 3.1), and justify it by the trade-off between generalisability (A), control/precision (B) and realism (C). Mention the three small studies planned over the 3 months where relevant.

## 5. HARD GUARDRAILS (NON-NEGOTIABLE)

1. **Never fabricate citations.** Never invent or guess authors, titles, venues, years, page numbers or DOIs. Cite **only** works that are present in the member's `members/<name>/papers/` folder (Zotero `.bib` export, PDF, or summary notes) or in a verified `.bib` the member provides.
   - The "Danh sách bài gợi ý" in `outline.md` section 7.3 is a **search list, not a verified source**. Treat it as unverified until the member adds the real record to `papers/`.
   - If a claim needs a citation and no verified source exists, write `[CITATION NEEDED: <topic>]` and tell the member which kind of paper to find on Google Scholar.
   - If metadata in `papers/` is incomplete, flag it; do not fill it in from memory.
2. **Never fabricate benchmark numbers.** Use numbers only from real `DoAn` results or from measurements the member actually ran and provided. Measured baselines currently known from `DoAn` (re-check against the original files before quoting):
   - Full hybrid pipeline, FP32: Precision 97.62%, Recall 82.0%, F1 89.13%, 66.02 ms/function.
   - Tier 1 alone: Precision 100%, Recall 54.75%, F1 70.76%, 2.07 ms/function.
   - Tier 2 weakness: Type-4 recall 28%; 8% of non-clone samples flagged as false positives.
   - Dynamic INT8: 103.63 ms/function (slower than FP32), Specificity 0%; FP32 model ~502 MB; `unixcoder_matmul_int8.onnx` not yet benchmarked.
   - Licence side: ~20 base reference functions, fixed `LICENSE_RISK_MAP`; no SPDX/header/`LICENSE` reader, no compatibility matrix. Shared test set `data/synthetic_testset.json` (500 samples).
   - Anything not yet measured is a **target**: place it only in *Expected Results*, *SMART objectives* or *Evaluation Plan*, and phrase it as a target ("aims to", "target"), never as an achieved result.
3. **Google Doc version log.** Remind the member to move progress into their own Google Doc **incrementally** after each working session and at each literature-review round (Workshop **2.3, 3.2, 4.2**), update the version log (version, date, author, changes, feedback addressed), and not paste the whole draft at the last minute. Criterion 8 grades the version log.
4. Do not write the whole proposal in one shot unless asked; work section by section with the member, and keep the member as the author.

## 6. Where things go

- `members/<name>/outline.md` — the member's outline (Vietnamese), the starting point.
- `members/<name>/papers/` — the member's real Zotero `.bib` exports, PDFs and paper summaries.
- `members/<name>/drafts/` — section drafts (`01_introduction.md`, …) and audit reports.
- `group/` — shared group proposal and slide plan (see `group/README.md`).

## 7. Slash commands

- `/summarize-paper <file or paper>` — summarise a real paper with `docs/article_summary_template.md`.
- `/check-rubric <draft>` — audit a draft against the 8 rubric criteria and scope boundaries.
- `/check-ieee <draft>` — audit IEEE formatting and prose style.
