# BMC Health Services Research submission package (Research article)

Target: *BMC Health Services Research* (BMC Series, Springer Nature), article type Research article, for the
collection "Implementing value-based care payment models in diverse health systems" (open, deadline 12 March 2027).
The journal's requirements, as read on 2026-10-29, are summarized in `../../standards/bmc-hsr/SOURCES.md`. Submitted
2026-10-30, frozen at release `v1.3.0`; resubmitted with technical amendments 2026-11-01, frozen at release `v1.3.1`; the
i-JMR version is frozen at tag `v1.2.0`.

## Checks before submitting

```bash
scripts/build.sh                                      # paper, supplement and strobe: PDF and DOCX
uv run python scripts/bmc_fields.py                   # plain-text fields, figure uploads and captions
uv run python scripts/check_numbers.py                # every number in the prose against the results
uv run python scripts/validate_bmc_compliance.py      # BMC's research-article rules, and line/page numbers in paper.docx
uv run pytest && uv run ruff check . && uv run ruff format --check .
```

Recorded 2026-10-29: abstract 341/350 words in BMC's 5 sections (348/350 at `v1.3.1`); 8 keywords (3 to 10); 3 tables and 4 figures, titles
within 15 words; 2 additional files numbered by first citation; references in BioMed Central (Vancouver) style with
URLs and access dates; Word file double-spaced with line and page numbers. There is no word limit for research articles.

## Files

| Upload or field | File |
|---|---|
| Manuscript (Word) | `../../paper.docx` (title page, abstract, text, declarations, references, table and figure titles and legends) |
| Figures 1-4 (separate files) | `figures/Figure1.png` to `figures/Figure4.png` (flattened onto white, closely cropped); titles and legends are in the manuscript, and in `figures/FigureN.caption.txt` |
| Additional file 1 | `additional-files/Additional file 1.docx`, a copy of `../../strobe.docx` (STROBE checklist) under the name BMC requires; uploaded under Related files, which are not published |
| Additional file 2 | `additional-files/Additional file 2.docx`, a copy of `../../supplement.docx` (eTables and eMethods) under the name BMC requires |
| Cover letter | `cover-letter.docx`, made from `cover-letter.md` (or `cover-letter-plaintext.txt` for a text box) |
| Title, abstract, keywords | `title-plaintext.txt`, `abstract-plaintext.txt`, `keywords-plaintext.txt` |
| Trial registration, if asked on its own | `trial-registration-plaintext.txt` |

## Submitting

The author signs in, enters personal data, answers the declarations and attestations, and submits. The form's order
may differ from this list.

1. **Journal and article type:** BMC Health Services Research, Research article; choose the collection
   "Implementing value-based care payment models in diverse health systems" if the form offers it (the cover letter
   names it either way).
2. **Author details:** Samuel Thomas Harrold, ORCID 0009-0008-4596-6921, samuel.harrold@gmail.com, "Independent Researcher"
   added as the institution (the manuscript says "Independent researcher"; "No affiliation", used first, was not accepted).
3. **Title, abstract, keywords** from the plain-text files.
4. **Declarations** as in the manuscript: ethics (not human subjects research; public aggregate data), consent for
   publication not applicable, data in Zenodo and OSF, competing interests (employment at Indiana University Health,
   no role), no funding, sole author.
5. **Fee:** the APC is USD 3,450 on acceptance. The form also offers a discount or waiver request, handled outside
   this repository.
6. **Licence:** CC BY 4.0, the author's choice; it matches the manuscript repository's licence (the journal also
   offers CC BY-NC-ND).
7. **Peer review:** transparent. If the article is published, the reviewers' reports are published with it,
   unsigned. That overrides, for this journal, the rule that reviews stay in the private repository.
8. **Suggested reviewers** (optional): kept in the private repository, not here, because the list names third parties.
9. **Files:** upload as in the table above.
10. **Preprint:** the author opted into Research Square's In Review at submission (public, permanent, CC BY 4.0). No
    preprint had been posted when the cover letter was written.

## After submission

- Submitted 2026-10-30 as submission 4da9e43f-ce07-405e-b4d5-e76ae011bc7c; recorded in the repository README, with the
  confirmation email in `../mssp-paper-2026-private/correspondence/`. Add the manuscript number and the preprint DOI when
  they are assigned.
- What was submitted is release `v1.3.0`, which Zenodo archives.
- Technical amendments were requested on 2026-11-01. The amended `paper.docx` (sha256 723b0df08b3f4fae...) differs from
  `v1.3.0` only in Availability of data and materials: the Zenodo record, the later repository commit and the post are
  linked inline, as the form's Data Availability text already had them, so those 3 entries leave the reference list (67
  to 64; no other number changes). In the form, the STROBE checklist moves to Related Files and the author's
  institution changes from "No affiliation" to "Independent Researcher". Resubmitted 2026-11-01, frozen at release
  `v1.3.1`. The additional files and the form's Data Availability text do not change. Related files are not published,
  so the manuscript's "Additional file 1" may need changing at proofs.
- Technical check passed 2026-11-02; peer reviewed; not accepted 2026-12-16. The project is closed.
- A decision appears here only as its outcome; editors' reasons and reviews stay private until the journal publishes
  them.
