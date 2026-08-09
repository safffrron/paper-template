# NeurIPS 2026 starter

This folder uses the official `neurips_2026.sty` and mandatory
`checklist.tex`. `main.tex` compiles as an anonymous Main Track submission by
default.

## Overleaf

Upload everything in this folder to a new Overleaf project and choose
`main.tex` as the main document. The default pdfLaTeX compiler is suitable.

## Modes

Keep exactly one NeurIPS package line active in `main.tex`:

```tex
\usepackage[main]{neurips_2026}        % anonymous Main Track submission
\usepackage[preprint]{neurips_2026}    % public preprint
\usepackage[main,final]{neurips_2026}  % camera-ready after acceptance
```

Other official track options are documented beside those lines. Complete every
answer in `checklist.tex` before submission; its TODOs are intentionally left
visible. For NeurIPS 2026, the Main Track content limit is 9 pages, excluding
references, optional appendices, acknowledgements, and the checklist. Verify
the [current handbook](https://neurips.cc/Conferences/2026/MainTrackHandbook)
before submission.
