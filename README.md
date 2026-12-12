# Common Medical Surgeries

**Common Medical Surgeries: A Comprehensive Reference** is a LaTeX book project covering surgical procedures and operative techniques. The manuscript is organized alphabetically and presents each procedure in a consistent educational format, including its indications, relevant anatomy, principles, technique, preparation, risks, recovery, follow-up, outcomes, and references.

## Intended use

This project is an educational reference for healthcare students and professionals. It is not a substitute for current clinical guidelines, local protocols, specialist supervision, or individualized medical advice. The manuscript itself states that expert review is required before clinical use.

## Repository layout

- `medical_surgeries.tex` — Main LaTeX document, front matter, shared formatting, and chapter order.
- `chapters/` — Individual procedure chapters included by the main document.
- `EXPANSION_GUIDE.md` — Editorial and LaTeX requirements for expanding and maintaining chapters.
- `medical_board_readiness_assessment.md`, `procedure_coverage_report.md`, and `quality_audit_report.md` — Project assessment and coverage notes.

## Build the PDF

Install a LaTeX distribution with `pdflatex` and the packages used by the document (including `geometry`, `graphicx`, `booktabs`, `longtable`, `multirow`, `array`, `amsmath`, `amssymb`, `xcolor`, `hyperref`, `enumitem`, `caption`, and `tocloft`). TeX Live and MiKTeX provide these packages.

From the repository root, run `pdflatex` twice so the table of contents and cross-references can settle:

```sh
pdflatex medical_surgeries.tex
pdflatex medical_surgeries.tex
```

The output is `medical_surgeries.pdf`. LaTeX auxiliary files and generated PDFs are ignored by Git.

## Editing chapters

Before changing chapter content, read `EXPANSION_GUIDE.md`. It defines the required section order, formatting conventions, and content expectations. Chapters are included from `medical_surgeries.tex`; preserve the corresponding `\include{chapters/...}` entry when editing a chapter so it remains part of the book.

After edits, compile the book and review the generated PDF for LaTeX errors, missing content, and page-layout issues. Use authoritative, current clinical sources when revising medical content and ensure citations are included in the chapter.
