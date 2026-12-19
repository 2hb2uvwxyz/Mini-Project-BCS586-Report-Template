# VTU Mini Project (BCS586) LaTeX Report Template

A modular, ready-to-compile LaTeX report template formatted to **Visvesvaraya Technological University (VTU)** V Semester Mini Project standards.

* **Paper & Typography:** A4 size, Times New Roman 12pt, 1.5 line spacing (double spacing on Certificate & Declaration).
* **Margins:** Left `1.25"`, Right `1.00"`, Top `0.75"`, Bottom `0.75"`.
* **Structure:** Front Matter (`Cover`, `Certificate`, `Declaration`, `Acknowledgement`, `Abstract`), `Table of Contents`, `List of Figures`, `List of Tables`, **8 Chapters**, IEEE `References`, and `Appendix`.

---

## 1. Quick Start

You can compile this template locally (TeXstudio, VS Code + LaTeX Workshop) or in any browser-based collaborative LaTeX editor such as **[LetX](https://letx.app "letx.app")**:

1. Click **Code → Download ZIP** at the top of this repository.
2. Upload the `.zip` archive into your online LaTeX editor (e.g., **New Project → Upload a zip** on [LetX](https://letx.app "letx.app")) or extract it locally.
3. Invite your teammates via the editor's **Share** option to collaborate in real time.
4. Compile using `report_main.tex` as the main document (detected automatically in online editors like LetX; in local editors like TeXstudio, open `report_main.tex` and choose **Options → Root Document → Set Current Document as Explicit Root** before building).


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
└── img/                             # Institution logos, diagrams, graphs, and screenshots
