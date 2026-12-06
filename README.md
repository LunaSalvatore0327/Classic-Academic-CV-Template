# Classic Academic CV Template (LaTeX)

A clean, single-column, monochrome LaTeX template for European-style academic and graduate-application CVs (A4).

## Features
- **Zero third-party dependencies:** Built on standard `article` with pre-installed TeX Live packages (`geometry`, `lmodern`, `microtype`, `tabularx`, `fancyhdr`, `hyperref`).
- **Overleaf & local ready:** Compiles cleanly with `pdfLaTeX`, `LuaLaTeX`, or `XeLaTeX` without installing custom `.cls` or `.sty` files.
- **Modular structure:** Edit personal details once in the `BASIC CONFIG` block and add or remove entries with `\cvsection`, `\cventry`, `\cvlist`, and `\cvskill`.

## Usage
1. Upload `universal_academic_cv_template.tex` to [Overleaf](https://www.overleaf.com/) (or compile locally with `lualatex universal_academic_cv_template.tex`).
2. Replace the placeholder fields in `BASIC CONFIG` and each section with your own information.
3. Insert `\newpage` before any entry if a section splits awkwardly across pages.

## Licence
MIT Licence — free to use and adapt.
