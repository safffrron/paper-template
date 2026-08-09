# ML Conference LaTeX Starters (2026)

Three self-contained, Overleaf-ready paper starters using the official 2026
conference style files:

- `ICML-2026/`
- `NeurIPS-2026/`
- `ICLR-2026/`

Each folder has the same section layout, a starter bibliography, a figure
directory, and venue-specific submission/camera-ready switches. Start an
Overleaf project by uploading one folder (or a ZIP of that folder), then set
`main.tex` as the main document.

## Local compilation

From inside any conference folder:

```bash
latexmk -pdf main.tex
```

Clean generated files with `latexmk -C`.

## Official sources

The bundled style assets are unmodified files from the official author kits:

- [ICML 2026 author instructions](https://icml.cc/Conferences/2026/AuthorInstructions)
- [NeurIPS 2026 paper template](https://media.neurips.cc/Conferences/NeurIPS2026/Formatting_Instructions_For_NeurIPS_2026.zip)
- [ICLR 2026 author guide](https://iclr.cc/Conferences/2026/AuthorGuide)

Conference rules change. Before submitting, re-check the current author guide
and replace the year-specific style kit if you are targeting another year.

## Suggested workflow

1. Pick the most likely venue and write in its folder.
2. Keep experimental claims, settings, seeds, compute, and limitations updated
   while experiments run.
3. Copy section text into another venue folder only when you decide to retarget;
   do not copy one venue's style file into another.
4. Compile in anonymous submission mode until acceptance.

The official conference files remain subject to their respective terms and
conference policies.
