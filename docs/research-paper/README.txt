ResearchPaper LaTeX project
===========================

Open this folder in VS Code and open main.tex.

The original document preamble and package setup from paper_updated.tex
have been preserved in main.tex. The document body has been split into
sections/*.tex without rewriting its content.

Build from this folder:
  latexmk -pdf main.tex

Or use LaTeX Workshop's Build LaTeX Project command with main.tex active.

If the source contains references to external image files, place those
assets in the figures/ folder and preserve/update their paths as needed.
