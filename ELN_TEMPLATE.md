---
layout: default
title: Electronic Lab Notebook Template
nav_order: 6
permalink: /eln
---
# Electronic Lab Notebook (ELN) Template

> An ELN is a permanent, dated, and searchable record of your experimental work. It is a cornerstone of scientific reproducibility and professional practice.

---

## Why Keep an ELN?

- Provides a **legal and scientific record** of your work.
- Allows you and others to **reproduce your experiments**.
- Documents your **thought process**, not just your results.
- Required for any research publication or patent application.

---

## Platform Recommendation

We recommend using **GitHub** (a Markdown workflow in a private repository) for your Electronic Lab Notebook paired with **Google Drive** for storing experimental data. Keep your dated Markdown notebook entries in GitHub and store raw or larger data files in Google Drive, linking directly to those data files from each notebook entry.

> **Tip:** Confirm your lab section's GitHub repository and Google Drive data folder setup with your TA or instructor before Week 1. New to lab or data terms? Keep the [Onboarding Glossary]({{ '/glossary' | relative_url }}) open while drafting your first entry.

---

## Using GitHub for Your ELN

Follow our dedicated onboarding repository alongside the CGs lab hub to set up your GitHub notebook:

<div class="guide-box">
  <p class="guide-label">Step-by-Step GitHub ELN Onboarding Guide <span class="guide-time">ccgoller/eln</span></p>
  <p>New to GitHub? Use our open-access <strong>Electronic Lab Notebooks (ELNs) in the Lab</strong> resource for step-by-step, point-and-click setup guides (GitHub web editor, VS Code, or GitHub Desktop — no coding experience required), ready-to-use Markdown templates, and a worked experiment entry.</p>
  <p class="guide-links">
    <a class="btn btn-primary" href="https://github.com/ccgoller/eln/tree/main">Open GitHub ELN Guide</a>
    <a class="btn" href="https://github.com/ccgoller/eln/blob/main/student-guidelines/README.md">Student Guidelines</a>
    <a class="btn" href="https://github.com/ccgoller/eln/blob/main/templates/example-experiment-entry.md">Worked Example Entry</a>
  </p>
</div>

| Audience / Need | Resource in `ccgoller/eln` | What You'll Find |
|---|---|---|
| **Students** | [Student Guidelines](https://github.com/ccgoller/eln/blob/main/student-guidelines/README.md) | Step-by-step GitHub account & repo setup, folder/ISO file-naming structure, recording entries, and FAIR best practices |
| **Templates & Examples** | [Templates & Evaluation Guide](https://github.com/ccgoller/eln/blob/main/templates/README.md) · [Worked Example](https://github.com/ccgoller/eln/blob/main/templates/example-experiment-entry.md) | Ready-to-use Markdown experiment, protocol, and weekly summary templates plus a sample lab entry |
| **Instructors & TAs** | [Instructor Setup Guide](https://github.com/ccgoller/eln/blob/main/instructor-setup/README.md) | Course organization setup, template repositories, student provisioning, and grading rubrics |
| **Troubleshooting** | [Frequently Asked Questions](https://github.com/ccgoller/eln/blob/main/FAQ.md) | Quick fixes for Git, SSH authentication, VS Code, file sizes, Markdown, and permissions |

Use the CGs repository at [ccgoller/cgs](https://github.com/ccgoller/cgs) as your shared protocol reference source, and keep your personal notebook entries in your own **private** repository or another TA-approved space rather than in this public site repository.

Recommended setup:

1. Walk through the [GitHub ELN Onboarding Guide (`ccgoller/eln`)](https://github.com/ccgoller/eln/tree/main) to set up GitHub, and keep [ccgoller/cgs](https://github.com/ccgoller/cgs) bookmarked for shared lab instructions and protocols.
2. Create your own private ELN repository for the semester.
3. Create a clear folder structure (for example: `notebooks/`, `data/`, and `images/`).
4. Create one Markdown notebook file in `notebooks/` for each experiment or lab day.
5. Keep experiment-specific files grouped in matching folders when useful (for example: `data/2026-09-02_BacterialTransformation/`).
6. Copy the ELN structure below into each new notebook and complete it in real time during lab.
7. Commit your updates regularly so each entry has a clear dated history.

Suggested file format for individual notebook entries:

```
YYYY-MM-DD_ExperimentTitle.md
```

**Example:** `2026-09-02_BacterialTransformation.md`

Keep lightweight summaries or figures in clearly labelled folders alongside each entry, and store raw or larger experimental data files (such as gel images, plate-reader exports, or spreadsheets) in **Google Drive** with a direct link in your Markdown entry.

---

## ELN Entry Structure

Every entry must contain **all six sections** below. Use the template for each experiment.

---

```
========================================================
EXPERIMENT ENTRY
========================================================
Title:      [Brief descriptive title]
Date:       [YYYY-MM-DD]
Researcher: [Your full name]
Lab Group:  [e.g., CGs Undergraduate Research]
Section:    [Your lab section number]
TA:         [TA name]
========================================================

## 1. Objective / Research Question
[State clearly what you are trying to accomplish or answer in ONE to THREE sentences.]

## 2. Background / Hypothesis
[Brief context (2–4 sentences). State your hypothesis in the form:
"If [independent variable] then [expected result] because [reasoning]."]

## 3. Materials
[List all reagents, equipment, and organisms used. Include:
- Reagent name, concentration/lot number if relevant
- Equipment model numbers where applicable
- Organism(s) and source/strain information]

## 4. Methods
[Describe EXACTLY what you did — enough detail for someone else to repeat it.
Reference the SOP if you followed a standard protocol, then note any deviations.
Use numbered steps.

Example:
1. Followed COMMON_PROTOCOLS.md §4 (Bacterial Transformation) with the following changes:
   - Used 2 µL plasmid DNA instead of 1 µL due to low concentration (see Calculation, below).
2. Plated 100 µL on LB+Amp plates.]

## 5. Results
[Record ALL data — even unexpected or "failed" results.

Include:
- Raw data tables
- Observations (colour, turbidity, colony morphology, etc.)
- Gel images, photographs, or raw data files (attach/embed, reference file name, or link to Google Drive)
- Calculations shown step-by-step

Example table:
| Plate | Colonies Counted | Dilution Factor | CFU/mL |
|---|---|---|---|
| 10⁻⁴  | 47 | 1 × 10⁻⁴ | 4.7 × 10⁶ |
| 10⁻⁵  | 5  | 1 × 10⁻⁵ | 5.0 × 10⁶ |]

## 6. Discussion / Interpretation
[Answer these questions in paragraph form:
1. Did your results support or refute your hypothesis? Explain.
2. Were there any anomalies or unexpected observations? What might explain them?
3. What sources of error could have affected your results?
4. What would you change or test next?]

## Signatures / Sign-off
Researcher: ________________________  Date: __________
TA review:  ________________________  Date: __________

========================================================
END OF ENTRY
========================================================
```

---

## ELN Submission Checklist

Before submitting each entry to your TA, confirm:

- All six sections are present and complete.
- Entry is dated on the **day the experiment was performed** (not backdated).
- Raw data is included — not just final calculated values.
- Deviations from the published protocol are noted.
- Any images/gels are labelled with your name, date, and lane/sample info.
- Calculations show all steps and units.
- No data has been erased — mistakes are crossed out with a single line and initialled.

---

## File Naming Convention

If submitting digital files, use the following format:

```
LastName_FirstName_YYYYMMDD_ExperimentTitle.ext
```

**Example:** `Smith_Jordan_20260902_BacterialTransformation.pdf`

---

## Tips for a High-Quality ELN

| Do | Don't |
|---|---|
| Write in the lab, in real time | Write from memory after the fact |
| Record instrument settings | Assume "I'll remember" |
| Note the lot numbers of reagents | Skip negative or failed results |
| Use ink (or locked digital entries) | Use pencil or white-out |
| Date and sign every page | Leave blanks to fill in later |

---

*Return to [Hub Home]({{ '/' | relative_url }})*
