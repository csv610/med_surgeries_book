# Common Medical Surgeries

**Common Medical Surgeries: A Comprehensive Reference** is an educational LaTeX book about surgical procedures and operative techniques. Procedure chapters are arranged alphabetically and cover topics such as indications, relevant anatomy, operative principles and technique, preparation, risks, recovery, follow-up, outcomes, and references. The book also includes appendices on surgical positioning, incisions, wound classification, and suture materials.

## Intended use

This manuscript is intended as an educational reference for healthcare students and professionals. It does not replace current clinical guidelines, local protocols, specialist supervision, or individualized medical advice. The manuscript requires expert review before clinical use.

## Repository contents

- `medical_surgeries.tex` — Main document, front matter, shared formatting, and chapter order.
- `chapters/` — Procedure chapters and surgical reference appendices included in the book.
- `EXPANSION_GUIDE.md` — Editorial, structural, and LaTeX guidance for maintaining and expanding chapters.
- `medical_board_readiness_assessment.md` — Medical board readiness assessment.
- `procedure_coverage_report.md` — Procedure coverage review.
- `quality_audit_report.md` — Quality audit notes.

## Build the PDF

Install TeX Live or MiKTeX with `pdflatex` and the document's required packages: `geometry`, `graphicx`, `booktabs`, `longtable`, `multirow`, `array`, `amsmath`, `amssymb`, `xcolor`, `hyperref`, `enumitem`, `caption`, and `tocloft`.

From the repository root, compile the main document twice to update the table of contents and cross-references:

```sh
pdflatex medical_surgeries.tex
pdflatex medical_surgeries.tex
```

The generated file is `medical_surgeries.pdf`. Git ignores the PDF and LaTeX auxiliary files.

## Contributing chapter updates

Read `EXPANSION_GUIDE.md` before editing chapter content. It specifies the required section order, formatting rules, and content expectations. Keep each chapter's `\\include{chapters/...}` entry in `medical_surgeries.tex` so the chapter remains in the book.

When revising clinical material, use authoritative, current sources and include citations in the chapter. After making changes, compile the book and inspect the PDF for build errors, missing content, and page-layout problems.
