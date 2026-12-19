# VTU Mini Project Report (BCS586) — Official LaTeX Template

This template follows the **VTU Project Report Formatting Guidelines** (A4, Times New Roman 12pt, 1.5 line spacing, Left margin 1.25", Right margin 1", Top/Bottom margins 0.75") and some guidelines for projects across **Machine Learning**, **Hardware + ML (AIoT)**, **Software Engineering**, and **Cybersecurity**.

---

## Where to Edit & Compile

1. **LetX (Recommended Cloud Editor — Free Unlimited Collaborators):**
   - Download this repository as a `.zip` (**Code -> Download ZIP**).
   - Sign in at [LetX](https://letx.app), click **+ New Project -> Upload project as zip**, and upload the `.zip` file.
   - Click **Share** to invite all team members to edit simultaneously in real time (free plan includes unlimited collaborators and 40 compiles/day).
   - Use the built-in **Lexi** assistant at the bottom of the editor to help format tables, verify citations, or resolve build errors.

2. **Overleaf (Alternative Cloud Backup):**
   - Import the same `.zip` into **Overleaf** (note: Overleaf's free tier limits projects to 1 collaborator and enforces compile-time limits).

3. **Offline Backup (TeXstudio):**
   - Compiles offline in **TeXstudio** using `pdfLaTeX` + `Biber`.


---

## Step-by-Step Customization Checklist

Search for `% TODO:` across the files below and replace all `<...>` placeholders:

1. **Front Matter (`cert cov dcl ack abs/`):**
* `01_title.tex`: Enter your **Project Title (ALL CAPS)**, **Team Members & USNs** (`2HB24CSXXX` or `2HB25CS4XX` — comment out unused rows or add a 5th row if applicable), and **Guide Name & Designation**.
* `02_certificate.tex`: Update Project Title, Team Members & USNs, and Guide Name (*HOD Dr. Manjula Ramannavar and Principal Dr. M. S. Patil are pre-filled*).
* `03_student_declaration.tex`: Update Team Members & USNs, Project Title, Guide Name, and signature table rows.
* `04_acknowledgments.tex`: Enter your **Guide Name**, **Evaluation Panel Member Name**, and customize the open-source platforms list if needed.
* `05_abstract.tex`: Write **1 concise paragraph (strictly under 100 words)** summarizing your problem, methodology, tools, and results, plus 5 Keywords. **Delete the unused domain examples** so your Abstract fits on a single page (`v`).

2. **Abbreviations & Images (`chapter/` and `img/`):**
* `chapter/00_abbr.tex`: Uncomment the domain abbreviations you used, merge them in **strict alphabetical order**, and remove unused rows.
* `img/`: Replace `system_architecture.png` (Fig. 3.1) and `output_screen.png` (Fig. 4.1) with your actual diagrams and screenshots.

3. **Main Chapters (`chapter/`):**
* `01_introduction.tex`: Fill in Background, Motivation, Project Objectives, and Scope.
* `02_review_of_literature.tex`: Summarize surveyed papers/systems, populate **Table 2.1**, and state your Problem Statement & Research Gaps.
* `03_algorithms_and_methodologies.tex`: Update **Table 3.1** (Hardware/Software specs), Preprocessing steps, keep only the **Domain-Specific Implementation** block (`Option A`–`D`) that matches your project, update **Algorithm 1**, and customize the execution steps.
* `04_results_and_discussions.tex`: Add your live **GitHub / Kaggle / Hugging Face / Streamlit / Gradio** URLs in **Table 4.1**, experimental metrics in **Table 4.2**, output screenshots, and functional test cases in **Table 4.3**.
* `05_conclusion_and_future_work.tex`: Summarize your completed work, contributions, and future scope.

4. **References (`bib/references.bib`):**
* Replace `ref1`–`ref3` with your surveyed IEEE/ACM papers and keep only the textbooks and tools you cite in the text.
