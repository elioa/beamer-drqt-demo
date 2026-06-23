# beamer-drqt-demo

A short Beamer demo of teaching-slide production: spec → code → compiled PDF, all in pdfLaTeX.

It shows:

- custom commands as the core — including a `\reveal` macro that fuses a custom command with Beamer overlay specs to drive click-to-reveal sequencing;
- the three overlay / staged-reveal patterns: multi-stage click-to-reveal, one-line-per-click build-up, and a fixed-column quick-fire table whose layout never shifts;
- a locked styling file (`drqtstyle.sty`) kept separate from the content (`main.tex`);
- a real economics figure rebuilt with my own IBA `Plot` framework (`ibaplot.sty`), built up one curve per click.

The final slide links to published work where the class and content are mine.

## Build

```
pdflatex main      # run twice for the frame counter
```

## Files

| File | Role |
|---|---|
| `main.tex`      | the deck (content + the staged figure) |
| `drqtstyle.sty` | locked house style + custom commands |
| `ibaplot.sty`   | IBA `Plot` framework — a pdfLaTeX-portable extract |
| `main.pdf`      | compiled output |
