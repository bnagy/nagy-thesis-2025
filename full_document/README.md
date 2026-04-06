# Full thesis document

LaTeX source for the complete thesis. Each chapter is a paper set up as a `subfile`, with shared preamble and bibliography configuration in `preamble/`.

## Files

- `nagy_thesis.tex` — primary build target (University of Antwerp submission format)
- `uantwerpenphdthesis.cls` — customised University of Antwerp PhD thesis class

## Building

```bash
pdflatex -shell-escape nagy_thesis.tex
biber nagy_thesis
pdflatex -shell-escape nagy_thesis.tex
pdflatex -shell-escape nagy_thesis.tex
```

Requires a full [TeX Live](https://tug.org/texlive/) installation (2022 or later), `biber`, and [Pygments](https://pygments.org/) (for `minted` code highlighting). Key packages used include `libertinus`, `biblatex`, `minted`, `microtype`, `scrextend`, and `metrix`; all are included in a standard full TeX Live install.

## Structure

- `preamble/` — shared configuration: fonts, packages, bibliography setup, hyperref, summaries, declarations
- `intro/` — introduction chapter
- `heroides/`, `bdi/`, `fail/`, `syntax/`, `metronome/`, `nux/` — paper chapters (each with `authorship.tex` and the main chapter `.tex`)
- `conclusion/` — conclusion chapter
