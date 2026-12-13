# LaTeX Beamer

- **Template / theme**: if the user gave a theme (.sty files, an Overleaf template, or a theme name), use it unchanged and put content inside it. Without one, use a minimal setup: `\documentclass[aspectratio=169]{beamer}`, a plain built-in theme, and remove navigation symbols with `\setbeamertemplate{navigation symbols}{}`.
- **Fonts**: keep the theme's fonts. For Chinese content compile with XeLaTeX and use `ctex` (or `xeCJK`); say which compiler is needed.
- **Claim titles** go in `\frametitle{...}`. They may be long; if they wrap to more than two lines, shorten the claim rather than shrinking the font.
- **Structure and navigation**: use `\section` / `\subsection`. A recurring agenda with the current section highlighted comes almost for free:
  ```latex
  \AtBeginSection[]{\begin{frame}{Outline}\tableofcontents[currentsection]\end{frame}}
  ```
  Only add it if stage 3 chose this level of navigation. Many themes can show the current section in the headline as a section marker.
- **Figures**: `\includegraphics[width=...]{...}`, cropped with `trim` and `clip` to the panel being discussed. Give the figure most of the frame. Remind the user that figure files must be uploaded alongside the .tex (e.g. to Overleaf).
- **Credits**: one consistent small command, e.g. a custom `\credit{...}` placed at the bottom of the frame.
- **Build-up**: overlays (`\only`, `\onslide`, `\pause`) are acceptable here because the output is a PDF and does not break on other computers. Use them for building a diagram, not for revealing every bullet.
- **Speaker notes**: `\note{...}` per frame; mention that showing notes needs a presenter tool (e.g. pdfpc) or `\setbeameroption{show notes on second screen}`.
- **Backup slides**: put them after `\appendix`; the `appendixnumberbeamer` package keeps them out of the main slide count.
- Deliver a .tex file that compiles; list the packages and compiler it needs. If you can compile in the environment, do so and check the PDF.
