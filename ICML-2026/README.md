# ICML 2026 starter

This folder uses the official `icml2026.sty` and `icml2026.bst` files.
`main.tex` compiles as an anonymous review submission by default.

## Overleaf

Upload everything in this folder to a new Overleaf project and choose
`main.tex` as the main document. The default pdfLaTeX compiler is suitable.

## Modes

In `main.tex`, keep exactly one ICML package line active:

```tex
\usepackage{icml2026}            % anonymous submission (default)
\usepackage[preprint]{icml2026}  % public preprint
\usepackage[accepted]{icml2026}  % camera-ready only after acceptance
```

For ICML 2026, the initial main body limit is 8 pages; references and
appendices follow. Verify all current requirements in the
[official author instructions](https://icml.cc/Conferences/2026/AuthorInstructions)
before submission.
