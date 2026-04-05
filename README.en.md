# GlobeCom Paper Starter

[English](README.en.md) | [简体中文](README.zh-CN.md)

This repository is a generic LaTeX starter for IEEE GLOBECOM-style conference papers.
It is built on the standard `IEEEtran` conference class and keeps the tracked content neutral, reusable, and safe for public sharing.

Suggested repository name: `ieee-globecom-paper-starter`

## Layout

- `main.tex`: main entry point
- `sections/00_abstract.tex`: abstract placeholder
- `sections/01_section_one.tex`: body placeholder one
- `sections/02_section_two.tex`: body placeholder two
- `sections/03_section_three.tex`: body placeholder three
- `sections/04_section_four.tex`: body placeholder four
- `sections/05_section_five.tex`: body placeholder five
- `sections/06_acknowledgment.tex`: optional acknowledgment
- `sections/author.tex`: author block placeholder
- `references.bib`: optional bibliography file

## Principles

- Neutral and reusable placeholder text
- References disabled by default
- No project-specific method naming, formula flow, or evaluation narrative
- A single universally known sample equation for math formatting checks
- Intentionally generic section filenames that you can rename later

## How To Use

1. Update the paper title in `main.tex`
2. Fill in `sections/author.tex`
3. Replace `sections/01_section_one.tex` through `sections/05_section_five.tex` with your own content
4. Uncomment the bibliography lines in `main.tex` only when you are ready to add references

## Note

This is a reusable starter, not a copy of an official event package.
Before final submission, you should still verify the format against the author instructions for your target year.

## Compile

By default, run:

```powershell
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

If you later decide to use references, uncomment the bibliography lines in `main.tex` and run:

```powershell
bibtex main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```
