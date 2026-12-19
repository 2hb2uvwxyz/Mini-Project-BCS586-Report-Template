# VTU Mini Project (BCS586) LaTeX Report Template — AMBIT, Belagavi

This repository provides a ready-to-compile LaTeX report template formatted strictly to **Visvesvaraya Technological University (VTU)** and **Anuvartik Mirji Bharatesh Institute of Technology (AMBIT), Belagavi** V Semester Mini Project standards.

* **Paper & Typography:** A4 size, Times New Roman 12pt, 1.5 line spacing (double spacing on Certificate & Declaration).
* **Margins:** Left `1.25"`, Right `1.00"`, Top `0.75"`, Bottom `0.75"`.
* **Structure:** Front Matter (`Cover`, `Certificate`, `Declaration`, `Acknowledgement`, `Abstract`), `Table of Contents`, `List of Figures`, `List of Tables`, **8 Chapters**, IEEE `References`, and `Appendix`.

---

## 1. Quick Start (Free Online Setup on LetX)

No local LaTeX installation is required. You can edit and compile collaboratively in your browser using **[LetX](https://letx.app)**:

1. At the top of this GitHub page, click **Code → Download ZIP**.
2. Sign in to **[LetX](https://letx.app)** and click **New Project → Upload a zip** to upload the downloaded archive.
3. Click **Share** inside LetX to invite all team members (supports unlimited real-time collaborators on the free tier).
4. Click **Recompile** to generate the PDF.

### Tips for Managing Free Compile & AI Limits (4-Member Teams)
* **Batch Your Edits:** Edit multiple `.tex` files or an entire section before clicking **Recompile**, rather than recompiling after every small line edit (free accounts receive 40 compiles/day).
* **Rotating `.zip` Backup Strategy:** If one teammate reaches their daily compile or Lexi AI prompt limit, click **Menu → Download ZIP** in LetX. Another teammate can log into their own free LetX account, click **New Project → Upload a zip**, and continue right where the previous member left off.

---

## 2. Repository Structure

```text
Mini-Project-BCS586-Report-Template/
├── report_main.tex                  # Root file & centralized Project Details Form
├── bib/
│   └── references.bib               # IEEE BibTeX bibliography entries
├── cert cov dcl ack abs/
│   ├── 01_title.tex                 # Cover / Title Page
│   ├── 02_certificate.tex           # Certificate Page (Page i)
│   ├── 03_student_declaration.tex   # Student Declaration Page (Page ii)
│   ├── 04_acknowledgments.tex       # Acknowledgement Page (Page iii)
│   └── 05_abstract.tex              # Abstract & Keywords Page (Page iv)
├── chapter/
│   ├── 01_introduction.tex          # Chapter 1: Introduction
│   ├── 02_literature_survey.tex     # Chapter 2: Literature Survey
│   ├── 03_system_requirements.tex   # Chapter 3: System Requirements Specification
│   ├── 04_system_design.tex         # Chapter 4: System Design
│   ├── 05_implementation.tex        # Chapter 5: Implementation
│   ├── 06_testing.tex               # Chapter 6: Testing
│   ├── 07_results_and_snapshots.tex # Chapter 7: Results and Snapshots
│   ├── 08_conclusion.tex            # Chapter 8: Conclusion and Future Enhancement
│   └── 09_appendix.tex              # Appendix: Application Snapshots
└── img/                             # Logos, diagrams, graphs, and UI screenshots
