# KDP & EPUB Prep — manual edition

[![skills.sh](https://skills.sh/b/WinSoftLabs30/kdp-epub-prep-skill)](https://skills.sh/WinSoftLabs30/kdp-epub-prep-skill)


Free agent skill. Build an EPUB 3 from Markdown chapters by hand, audit any EPUB against
24 structural rules, score it 0-100 and end with one verdict: **Ready / Almost / Needs work
/ Broken** — plus a fix beside every finding.

An EPUB is a ZIP with a strict front door. Most "corrupt" or "no table of contents"
complaints come down to one entry in the wrong place, a missing package field or a link to
a file that is not there. This skill turns your agent into the reviewer who checks that by
hand, before you upload anything.

## What it does

1. Reads a manuscript folder (`book.json`, `*.md` chapters sorted naturally, optional
   `cover.png` / `cover.jpg` / `cover.jpeg`) or an existing EPUB as a ZIP.
2. Walks six critical, ten high, six medium and two low rules: readable ZIP, `mimetype`
   present/exact/stored/first, `container.xml` and its rootfile, OPF XML and metadata,
   manifest files, spine references, the nav document, internal links, empty chapters,
   language, OPF version, toc links, image alt text, duplicate ids, empty spine, cover and
   stylesheet.
3. Scores with fixed deductions — critical 25, high 12, medium 6, low 2 — at most 3
   findings per rule, and bands Ready 90+, Almost 75+, Needs work 50+, Broken under 50. An
   unreadable archive is 0/100 with that one finding.
4. Repairs only what is safe on a copy: `mimetype`, `container.xml` when exactly one OPF
   exists, missing title/identifier/language (kept deterministic), and a generated
   `nav.xhtml` from spine titles. Everything else is reported as not auto-fixed.
5. Builds an EPUB 3 by hand from Markdown: XHTML pages with escaped content and unsafe
   links defused, cover page, stylesheet, nav, OPF package, container, and a ZIP with
   `mimetype` stored first at a fixed timestamp.
6. Fills a fixed Markdown report template with the verdict first and a fix for every
   finding, or before/after scores for a fix pass.

## Scoring at a glance

```
score = max(0, 100 - deductions)      each rule counts at most 3 findings
```

- Critical (25): `zip-unreadable`, `mimetype-missing`, `mimetype-wrong`,
  `container-missing`, `opf-missing`, `opf-invalid-xml`.
- High (12): `mimetype-not-first`, `mimetype-compressed`, `container-bad-rootfile`,
  `metadata-title-missing`, `metadata-identifier-missing`, `manifest-item-missing-file`,
  `spine-item-missing-manifest`, `nav-missing`, `internal-link-broken`, `chapter-empty`.
- Medium (6): `metadata-language-missing`, `opf-version-old`, `nav-toc-empty`,
  `image-alt-missing`, `duplicate-id`, `spine-empty`.
- Low (2): `cover-missing`, `css-missing`.
- Bands: **Ready** 90+, **Almost** 75+, **Needs work** 50+, **Broken** under 50.

## Install

```
npx skills add WinSoftLabs30/kdp-epub-prep-skill
```

Copy `SKILL.md` into your agent's skills folder, or install it from the Agensi listing.

## Use — three things to ask

1. "Build an EPUB from these Markdown chapters and a cover, then check it."
2. "Score this EPUB and tell me why my reader rejects it."
3. "Fix what is safe in this EPUB, write it to a new file and list what I still need to fix."

## Manual vs paid

- **Manual (this skill):** your agent unzips, reads, scores and writes the report by hand.
  Free, no install, works in any chat.
- **Paid edition:** the **KDP & EPUB Prep** CLI by WinSoftLabs does the same work in one
  deterministic command: `build` from a manuscript folder, `check` with Markdown or JSON
  output and a `--min-score` CI exit code, `fix` that repairs a copy and never touches the
  input, shipped with a 150-test suite. Use the manual edition to try the method; pick the
  paid edition when you want it automated and repeatable.

Paid edition on Agensi: [KDP & EPUB Prep](https://www.agensi.io/r/WINSOFTLABS30?to=/skills/kindle-epub-fixer-pass-kdp-validation-first-try).

## Honest limits

- Manual method only: your agent inspects the ZIP and XML with whatever tools it has, so
  quality depends on following the checklist. There are no scripts, no parser and no SAX
  validator here.
- The rubric checks structure, not prose, spelling, print resolution or how a specific
  reader lays out the book.
- Building from Markdown covers the listed subset (headings, paragraphs, emphasis, inline
  code, lists, fenced code, links, rules). Tables, footnotes, images inside chapters and
  nested lists are not covered.
- No DOCX import, no PDF export, no KDP upload, no DRM, no image optimisation. An unreadable
  or encrypted archive scores 0 and stops.
- Repair never invents link targets, alt text, chapters or ids; those stay on your list.

## License

MIT No Attribution — see `LICENSE`. Copyright 2026 WinSoftLabs.
