---
description: Summarise a real paper (PDF/text/notes) with the teacher's article summary template and produce a Zotero note snippet
argument-hint: <path to paper PDF/text/notes in members/<name>/papers/>
---

Summarise the paper given in: $ARGUMENTS

Follow these steps:

1. **Locate the source.** If no argument is given, list the files in the current member's `papers/` folder and ask which one to summarise. If the file cannot be read, stop and say so. Do not summarise a paper from memory or from its title alone.
2. **Read the teacher's template** in `docs/article_summary_template.md` and use exactly its headings.
3. **Identify the member and topic.** Work out which member folder the paper belongs to and read that member's `outline.md` so the "Relevance" section is specific.
4. **Bibliographic data.** Take title, authors, venue, year and DOI only from the PDF/text or from a `.bib` entry in the same `papers/` folder. For any field that is missing or unclear, write **[MISSING — verify]**. Never guess or complete metadata from memory.
5. **Write the summary** in English, in complete sentences:
   - 1 Problem context; 2 Problem description (incl. importance and sub-problems); 3 Proposal (each contribution); 4 Method; 5 Results & Evaluation (numbers exactly as reported in the paper) and Threats to validity; 6 Limitations/Gaps and future work; 7 Relevance to the member's individual topic and to the Group 8 topic, plus an overlap check with the other four members' branches.
   - Include the ADAS subsections only if the paper is actually about ADAS.
6. **Zotero note snippet.** Add the short note block from the template, ready to paste into the Zotero item note.
7. **Save** the summary as `members/<name>/papers/<short-paper-name>_summary.md` (ask if the member folder is unclear) and show the path.
8. **Report** at the end: missing metadata, claims you could not verify from the source, and whether the paper overlaps another member's scope.
