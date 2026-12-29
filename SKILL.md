---
name: KDP & EPUB Prep (Manual Edition)
description: Build and audit an EPUB 3 ebook by hand from Markdown chapters or an existing EPUB. Use when the user wants to turn Markdown into an EPUB, find out why an EPUB is rejected or opens without a table of contents, score an EPUB 0-100 against 24 structural rules, or get a report with a fix beside every finding. Manual method only, no scripts.
---

# KDP & EPUB Prep (manual edition)

The method by hand, with the editor, terminal and ZIP tools the host agent already has. No
scripts ship: inspect the EPUB as a ZIP, read the OPF, walk the 24-rule rubric and hand back
one scored report with a fix beside every finding. An EPUB is a ZIP with a strict front door:
if `mimetype` is not first, stored and exact, some readers never open it. The paid
**KDP & EPUB Prep** CLI by WinSoftLabs automates this; this skill is the checklist.

## 1. Scope

- Markdown folder: `book.json` (title, author, language, description — optional), `*.md`
  chapters sorted naturally (`2-two.md` before `10-ten.md`), optional `cover.png|jpg|jpeg`.
- Existing EPUB: inspect only; a repaired copy goes to a new path, never the original.
- Read-only checks: `unzip -l` (first entry must be `mimetype`), `unzip -p <book.epub> <entry>`
  (`mimetype`, container, OPF), `file`, an XML parser, grep for `href` and `<img>`. No KDP
  upload or online validator unless asked. Record what you inspected.

## 2. Container rules


| # | Rule | Severity | Points | What to check |
| --- | --- | --- | ---: | --- |
| 1 | `zip-unreadable` | critical | 25 | Unreadable ZIP: truncated, encrypted, ZIP64, unsupported method, CRC or size mismatch. |
| 2 | `mimetype-missing` | critical | 25 | No `mimetype` entry at the archive root. |
| 3 | `mimetype-wrong` | critical | 25 | Content is not exactly `application/epub+zip` (no newline, no BOM). |
| 4 | `container-missing` | critical | 25 | No `META-INF/container.xml`. |
| 5 | `opf-missing` | critical | 25 | No package document at the path the container names (or none at all). |
| 6 | `opf-invalid-xml` | critical | 25 | OPF does not parse as XML (unescaped `&`, unclosed tag, bad quoting); report the line. |
| 7 | `mimetype-not-first` | high | 12 | `mimetype` exists but another entry is physically first. |
| 8 | `mimetype-compressed` | high | 12 | `mimetype` is compressed (method 8) or has an extra field; it must be stored (method 0). |
| 9 | `container-bad-rootfile` | high | 12 | container.xml is malformed, or its `<rootfile full-path>` is not an archive entry. |

An unreadable archive scores **0/100 (Broken)** with `zip-unreadable` as the only finding;
stop there. When `container-bad-rootfile` fires, fall back to `OEBPS/content.opf` or the
single `.opf` present so the rest of the book can still be checked.

## 3. Package rules

| # | Rule | Severity | Points | What to check |
| --- | --- | --- | ---: | --- |
| 10 | `metadata-title-missing` | high | 12 | No non-empty `<dc:title>`. |
| 11 | `metadata-identifier-missing` | high | 12 | No non-empty `<dc:identifier>`; `unique-identifier` should point at it. |
| 12 | `manifest-item-missing-file` | high | 12 | Manifest `<item href>` not in the archive; skip the nav item (rule 14). |
| 13 | `spine-item-missing-manifest` | high | 12 | Spine `<itemref idref>` with no manifest item of that `id`. |
| 14 | `nav-missing` | high | 12 | No manifest item with `properties="nav"`, or its file is missing. |
| 15 | `internal-link-broken` | high | 12 | Relative XHTML `href` to a missing archive path; external URLs are not fetched. |
| 16 | `chapter-empty` | high | 12 | Spine XHTML whose body has no text and no images. |
| 17 | `metadata-language-missing` | medium | 6 | No non-empty `<dc:language>`. |
| 18 | `opf-version-old` | medium | 6 | Package `version` below `3.0` or absent. |
| 19 | `nav-toc-empty` | medium | 6 | No links inside `<nav epub:type="toc">`. |
| 20 | `image-alt-missing` | medium | 6 | An `<img>` without `alt`. `alt=""` is valid for decorative images. |
| 21 | `duplicate-id` | medium | 6 | The same `id` appears twice in one document. |
| 22 | `spine-empty` | medium | 6 | `<spine>` has no `<itemref>`. |
| 23 | `cover-missing` | low | 2 | No manifest item with `properties="cover-image"`. |
| 24 | `css-missing` | low | 2 | No manifest item with `media-type="text/css"`. |

Path resolution (12, 15): from the referring file's folder, apply `..`, strip `#fragment` and
`?query`, percent-decode, reject escapes above the root.

## 4. Scoring

- Deductions: critical 25, high 12, medium 6, low 2. Each rule counts at most **3**
  findings (list the first three, note "capped" for more — never hide them).
- `score = max(0, 100 - deductions)`. Bands: **Ready** 90+, **Almost** 75+, **Needs work**
  50+, **Broken** under 50.
- Counts are listed findings per severity after the cap. A missing cover or stylesheet is
  low (2): 98/100 is still Ready — say so.

## 5. Safe repairs by hand

Do these only on a copy at a new path and say which rules you repaired.

- **mimetype (2, 3, 7, 8):** write a plain `mimetype` holding exactly
  `application/epub+zip` (no newline). Rebuild the ZIP so it is first, stored (method 0), no
  extra field, no data descriptor; collapse duplicates into one.
- **container.xml (4, 9):** rebuild only when exactly one `.opf` exists:
  `<container version="1.0" xmlns="urn:oasis:names:tc:opendocument:xmlns:container"><rootfiles><rootfile full-path="OEBPS/content.opf" media-type="application/oebps-package+xml"/></rootfiles></container>`.
  With zero or several OPF candidates, report it instead.
- **Metadata (10, 11, 17):** fill only what is absent or blank, keeping existing values and
  attributes: `dc:title` -> `Untitled`, `dc:language` -> `en`, `dc:identifier` ->
  `urn:uuid:` from a hash of the input (stable, not random). Ensure `dcterms:modified` exists
  (default `2026-01-01T00:00:00Z`); it is not scored.
- **nav (14):** if the manifest has no nav item or the file is gone, generate
  `OEBPS/nav.xhtml` with `<nav epub:type="toc">` listing one link per spine XHTML document,
  title from `<title>` or the first heading (skip cover pages). Register it in the manifest
  with `properties="nav"`. It need not be in the spine; no spine targets, no nav.

Not auto-fixed — report with a suggested fix: broken links, missing alt text, duplicate
ids, empty chapters, missing manifest files, spine items with no manifest item, empty toc,
old OPF version, missing cover or CSS.

## 6. Building an EPUB 3 from Markdown by hand

1. **Folder:** title from `book.json` or the user; author `Unknown`, language `en` by
   default. Sort `*.md` naturally. Find `cover.png|jpg|jpeg`.
2. **Chapters:** one XHTML 5 file each at `OEBPS/text/chapter-NN.xhtml` (XML declaration,
   `<html xmlns="http://www.w3.org/1999/xhtml" xmlns:epub="http://www.idpf.org/2007/ops">`).
   Escape `&`, `<`, `>`; show raw HTML as text; drop `javascript:`, `data:`, `file:` and
   `vbscript:` links but keep the words. First `#` heading is the title; else the file name.
3. **Extras:** optional `OEBPS/text/cover.xhtml` (`<img src="../images/cover.EXT" alt="Cover: TITLE"/>`);
   `OEBPS/style.css` linked as `../style.css`; `OEBPS/nav.xhtml` with a toc list.
4. **Package** `OEBPS/content.opf` (`version="3.0"`, `unique-identifier="pub-id"`):
   metadata (`dc:identifier`, `dc:title`, `dc:language`, `dc:creator`, optional
   `dc:description`, `dcterms:modified` meta), manifest (nav, CSS, cover-image, cover page,
   chapters — unique ids), spine (cover, nav, chapters in reading order).
5. **Container:** `META-INF/container.xml` pointing at `OEBPS/content.opf`.
6. **ZIP:** `mimetype` first, stored, no newline; the rest deflated; fixed timestamp (for
   example `2026-01-01T00:00:00Z`) so the build is reproducible. Then run the rubric.

## 7. Report template

```
# EPUB Check — <file>

**Verdict: <Band> — <score>/100.** <c> critical, <h> high, <m> medium, <l> low finding(s).

- Version / Title / Identifier / Language / Modified: <value or (missing)>
- Manifest items: <n>; Spine items: <n>

## Findings

| # | Severity | Rule | File | Line | Message | Fix |
| ---: | --- | --- | --- | ---: | --- | --- |
| 1 | high | `mimetype-compressed` | `mimetype` |  | The mimetype entry is compressed... | Re-store it uncompressed, first. |

No findings. Every check passed.
```

Fix pass: print `Before` and `After` scores with bands, list repaired rule ids, then a
"Not auto-fixed" table of the remaining findings.

## 8. KDP pre-upload checklist

- Score Ready (90+); every critical/high finding resolved or explained.
- Title, author, language and unique identifier right; table of contents reaches every chapter.
- Cover is PNG/JPEG you like at thumbnail size (this method makes nothing for you).
- Open the EPUB in two readers and page through it; structure passing does not prove layout.
- Copyright page and front/back matter are yours to write.

## 9. Hard rules

- Never claim a book is "KDP ready" or "passes every reader". Say it scores N/100 and name
  what was not checked (KDP upload, readers, print cover, prose).
- Never invent alt text, chapters, link targets or ids to raise a score. Report them.
- Never modify the original EPUB in place; write a new file and say where.
- No network, online validators or LLM "review" unless asked.
- Reports carry no run timestamps; the only date is `dcterms:modified`.

Worked contrast: a clean folder is **100/100 (Ready)**; breaking mimetype (8), container (4),
title (10) and nav (14) gives **21/100 (Broken)**, and fixing those four gives **82/100**.

## Paid edition

Free manual edition of **KDP & EPUB Prep** by WinSoftLabs. The paid edition adds the
zero-dependency CLI: `build` makes a deterministic EPUB 3 from a Markdown folder, `check`
implements all 24 rules with Markdown or JSON output and `--min-score` for CI, and `fix` does
the safe repairs above on a copy with before/after scores. It ships a 150-test suite. Try the
method here; buy the paid edition for automation.
