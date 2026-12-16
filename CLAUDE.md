# CLAUDE.md

Guidance for AI coding agents working in this repository. Read `README.md` first (status, layout, Reproduce, Build).

**Closed 2026-12-16** (author's decision, after BMC Health Services Research did not accept the paper): start no revision
or submission unless the author reopens it. `reviews/2026-11-10-revision-plan.md` was never started.
If it is reopened, resume at "If resumed, start here" in `README.md`: the unverified concern about the H4 spending estimate.

## Rules

- **Never type a number by hand.** Tables come from `scripts/make_tables.py`, figures from `scripts/make_figures.py`,
  both from the committed results in `data/`. Every number in the prose must pass `scripts/check_numbers.py`; a cited
  figure that is not a study result goes in `data/number-allowlist.tsv` with its source.
- **Analysis results are copied, never recomputed here.** New post hoc work runs in
  `stharrold.github.io/analysis/mssp-benchmark-ratchet/posthoc/` (changing no registered file), then its JSON is copied
  to `data/posthoc/` with its sha256 in `data/README.md` and the script copied byte for byte to `posthoc/`.
- **Stage explicit paths** (never `git add -A`); `main` is public.
- **What was submitted is frozen by tag:** `medrxiv-v1` (declined by medRxiv 2026-10-28, never posted) and release
  `v1.2.0` (i-JMR ms 115640, not accepted 2026-10-29), and release `v1.3.0` (BMC Health Services Research, submitted
  2026-10-30), and release `v1.3.1` (the same submission with technical amendments, 2026-11-01; not accepted
  2026-12-16). Later changes go in a
  new release.
- **Private material lives in `../mssp-paper-2026-private`** (local git only, no remote): journal correspondence as
  Markdown exports (`correspondence/YYYYMMDD_Email_<Venue>-<ms>_<Topic>.md`), peer reviews, and the suggested-reviewer
  list. Never commit reviewer names, reviews or emails here. A journal decision appears here only as its outcome
  ("not accepted", "accepted", "revisions requested"); editors' reasons and review content stay private, since
  the paper links this repository and the next venue's editors and reviewers can read it.

## Commands

```bash
scripts/build.sh                     # tables, figures, PDF and DOCX of paper, supplement, strobe
uv run python scripts/check_numbers.py
uv run python scripts/validate_bmc_compliance.py
uv run python scripts/bmc_fields.py  # plain-text fields, figure uploads, named additional files, cover-letter.docx
uv run python scripts/validate_jmir_compliance.py --article-type original  # the frozen i-JMR format
uv run pytest && uv run ruff check . && uv run ruff format --check .
python3 scripts/audit_references.py  # evidence per reference in references/audit/ (git-ignored); outcome in references/AUDIT.md
```

## Gotchas

- **Word tables:** pandoc sizes every DOCX table to 5.5 in and reuses the PDF widths, so short values broke across
  lines. `scripts/include.lua` (`Table`, docx only) sets content-based minimum widths and `scripts/docx_tables.py`
  rescales grids to 6.5 in. Without Word, check layout by exporting through Pages (`open -a Pages` first, then `osascript`: open, `export ... as
  PDF`; the call needs the sandbox off), then `pdftoppm` the table pages. Pages ignores
  keep-with-next before a long table, so a stranded caption there is not a Word problem.
- **Rebuilds change DOCX bytes but not content** (timestamps). Compare `word/document.xml` hashes, and restore the
  committed files before a release if only metadata changed. To prove what an amendment touched, `diff` the
  `pandoc <file>.docx -t plain --wrap=none` text of `git show <tag>:paper.docx` and the new file.
- **Zenodo:** archives on a published GitHub release (`GITHUB_TOKEN= gh release create`), not on a tag push. Bump
  `CITATION.cff`, `pyproject.toml` and `uv lock` first, and run `uvx cffconvert --validate -i CITATION.cff` (`cff-version`
  is the schema, 1.2.0, not the release; no test covers it). Verify with the Zenodo API (it may answer scripts with 403: `curl -L`
  the concept DOI for the new record, then `fetch` the API from a Chrome tab). Cite the concept DOI
  10.5281/zenodo.23737045. A DOI exists only after the first release, so citing it in the paper took a second release.
- **BMC form (Springer Nature):** the pages are Files, Details, Authors, Declarations, Review. Figures go under "Upload
  figure(s)", not supplementary material, and additional files keep the names they are uploaded with. Extraction from the
  manuscript left the title empty and doubled the colon in "Trial registration::", so read Details back, also after
  replacing the manuscript (intact on 2026-11-01). Declaration text replaces the manuscript's and is what gets published,
  so paste the manuscript's wording. Supplementary material is published; Related files are not.
- **BMC technical check:** "No affiliation" was refused: on Authors, add "Independent Researcher" as an institution (name,
  country, city, Save), then pick it as Primary affiliation. The STROBE checklist belongs in Related files. References
  cited only in Availability of data and materials count as uncited (one cited only under Ethics passed), so link
  those inline there. Numbers follow first citation: dropping the last entries renumbers nothing, citing them earlier would.
- **Checking the BMC form before Submit:** on Files, hash each `a[data-object="file-name"]` in the page (`fetch`,
  `crypto.subtle`) against the local file. Other "Download file" links have empty hrefs and return the page, and the
  figures' links sit in a hidden section; the cover letter's link is on Review. `javascript_tool` truncates at about
  1,000 characters. Diff `pdftotext` of the saved Review page against the last one to catch unrequested changes.
- **Reading the Word file:** Pages shows no line numbers, and neither Word nor LibreOffice is installed here, so inspect
  `w:sectPr` too: `lnNumType` must follow `pgMar`, which `validate_bmc_compliance.py` checks.
- **Reference audit:** `scripts/audit_references.py` (`references/AUDIT.md`) covers citing sentences only; check claims in
  the abstract and cover letter by hand against the corrected body.
- **Independent assessments:** `reviews/YYYY-MM-DD-critical-assessment.md`, answered in `YYYY-MM-DD-response.md`. The
  author commissions them, so the rule against committing reviews (a journal's) does not cover them. Use a fresh agent,
  not a fork, and bar it from `reviews/`, `references/AUDIT.md`, `references/audit/`, the study's `BUILD-NOTES.md`, the
  private repository and git history; it still sees recent commit subjects in its session context. When to commit
  one is the author's call, since every committed file enters the next Zenodo release: the 2026-10-27 assessment went in
  with its response and the changes it led to, the 2026-11-10 one the same day with its revision plan, before any
  response. Numbers it recomputes are scratch until rerun as post hoc work.
- **Publisher copies stay mechanical:** full texts and screenshots become text by `pdftotext` or tesseract, never by
  transcribing them, and stay out of git. Crop screenshots to the page first: they can show the browser's other tabs.
- **JMIR form:** text fields as ASCII; the AI declaration is checkboxes only (no statement box), so the summary went in
  as editor-only material; the 11 checklist boxes must be ticked before "Add Another Reviewer" works; JMIR renames
  uploads itself; upload the `*.figure.png` copies, not `figures/*.png` (full size, transparent). "Contact Editor" is
  for scientific questions to an assigned editor; administrative notes go to ed-support@jmir.org with the ms number.
- **JMIR rules met here:** descriptive title naming the design, no abbreviations; Ethical Considerations in Methods;
  generative AI declared in the form, not Acknowledgments; access dates on online references; no spaces around = or <
  with *P*; numerals mid-sentence. Homepage (TOC) images may contain no text or diagrams.
- **medRxiv requires an organizational affiliation** that provides research oversight; it declined this independent
  submission. JMIR Preprints was opted into at submission, but no preprint was posted (author confirmed 2026-10-29).
