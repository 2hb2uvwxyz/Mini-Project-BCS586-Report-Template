# VTU Mini Project (BCS586) LaTeX Template

Formatted to VTU standards (A4, Times New Roman 12pt, 1.5 line spacing; margins: L 1.25", R 1", T/B 0.75").

## 1. Quick Start (Free Setup)

- **LetX (Recommended — Free Unlimited Collaborators):**
  1. Click **Code → Download ZIP** at the top of this GitHub page.
  2. Sign in at [LetX](https://letx.app) and select **Upload a zip** on the dashboard.
  3. Click **Share** inside the editor to invite teammates (40 free compiles/day).
- **Overleaf / Local Backup:** Upload the same `.zip` to Overleaf, or clone this repo locally and compile with `pdfLaTeX` + `Biber` in TeXstudio.

## 2. Files to Customize

Search for `% TODO:` and update each folder:

- **`cert cov dcl ack abs/`** (`01_title.tex` to `05_abstract.tex`): Add your title in ALL CAPS, student names/USNs, guide, and panel member. Keep the abstract strictly under 100 words on a single page and remove unused domain blocks.
- **`img/`**: Replace `system_architecture.png` and `output_screen.png` with your own diagrams and screenshots.
- **`chapter/`** (`01_introduction.tex` to `05_conclusion_and_future_work.tex`): Add objectives, literature survey, specs, your matching domain block (`Option A`–`D`), algorithm, links, test cases, and results.
- **`bib/references.bib`**: Replace sample citations with your surveyed papers and keep only cited entries.
- **`chapter/00_abbr.tex`**: List only used acronyms in strict alphabetical order.
