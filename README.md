# LaTeX Resume Source Code

## Directory Structure

```text
  main.tex                 content only (uses the building blocks listed at its top)
  private.example.tex      example private values to compile into the resume.
                           overridden by private.tex if present
  resume.sty               resume layout: header band, timeline, entry/skill rows, references
  design.sty               core design tokens (colors, fonts, type scale, icons,
                           page defaults); reusable by any branded document
                           via \usepackage{design}
  fonts/                   Sofia Sans, Sofia Sans Condensed, Martian Mono,
                           Font Awesome 7 Free (all OFL)
```

## Build

### VSCode

Install the [LaTeX Workshop Extension](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) as recommended by the workspace. The workspace is configured to automate builds with that extension using the provided preview window and run commands.

### Command Line

```sh
latexmk -xelatex -outdir=build main.tex
```

