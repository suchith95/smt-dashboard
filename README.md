# SMT Mastery Dashboard

> **Grade what students can do now. Let the system catch up.**

![Version](https://img.shields.io/badge/version-v0.47.7-0d6772)
![Phase](https://img.shields.io/badge/phase-design%20preview-a86d12)
![Data](https://img.shields.io/badge/data-simulated%20students%20only-b8402c)
![Build](https://img.shields.io/badge/build-single%20HTML%20file-2b7a46)
![Analytics](https://img.shields.io/badge/analytics-none-3a4db3)

The SMT Mastery Dashboard is a prototype grading tool. Teachers grade on a **1–4 mastery scale**, and the dashboard turns those scores into **PowerSchool-ready grades** and a **layered learner record**. Teachers don't have to keep a second spreadsheet, and an early struggle doesn't permanently drag down a student's final grade.

**[▶ Try the design preview](https://suchith95.github.io/smt-dashboard/)**

> [!WARNING]
> **Simulated data only. Do not enter real student information.**
> Every student in this preview is fictional. Roster import, score import, and backup restore are turned off.

> [!NOTE]
> **This is a design preview.** Feedback is anonymous and informal, and it is used only to improve the tool. It is not research data, and reviewing the preview does not make you part of any study.

---

## Contents

- [The problem](#the-problem)
- [How it works](#how-it-works)
- [Features](#features)
- [The 33-character SMT code](#the-33-character-smt-code)
- [How grades are calculated](#how-grades-are-calculated)
- [Reviewing the preview](#reviewing-the-preview)
- [Running it yourself](#running-it-yourself)
- [Privacy and data](#privacy-and-data)
- [Roadmap](#roadmap)
- [Background](#background)
- [Citation](#citation)
- [License](#license)

---

## The problem

Many teachers now organize instruction around mastery, reassessment, and flexible pacing. The systems that record grades were built for something else. Legacy Student Information Systems (SIS) such as PowerSchool are built around 0–100% point averages, seat-time credits, and A–F letters. That mismatch causes five recurring problems:

| Problem | What happens |
|---|---|
| **Averaging distortion** | A student who scores 1 in October and 4 in June is averaged down to a middling grade, even after reaching full proficiency. |
| **Double bookkeeping** | Teachers keep a shadow mastery spreadsheet alongside the official gradebook and translate scores by hand every marking period. |
| **Mixed signals** | Late penalties and participation points get blended into academic grades, so the grade no longer says what a student knows. |
| **Opaque transcripts** | A "B+" tells a college or employer nothing about which skills a student has mastered, or how they showed it. |
| **Structural limits** | The SIS has no place to store multiple attempts, rubric descriptors, or links to student work. |

This project builds a translation layer between the two systems: a bridge, not a replacement.

## How it works

```mermaid
flowchart TD
    A["<b>1. Classroom input</b><br/>1–4 rubric scores · evidence method<br/>work habits · retries and revision history"]
    B["<b>2. Translation engine</b><br/>named grading rules (rule ID + formula)<br/>33-character SMT code for every score"]
    C["<b>3a. Gradebook bridge</b><br/>PowerTeacher Pro import files<br/>averaging comparison · export log"]
    D["<b>3b. Layered learner record</b><br/>3-layer transcript · growth history<br/>Open Badges 3.0 / CLR export"]
    A --> B
    B --> C
    B --> D
```

The teacher scores once. The engine applies a named, versioned grading rule, encodes each score as a 33-character Standardized Mastery Taxonomy (SMT) string, and produces two outputs:
- a gradebook export the SIS can accept
- a richer learner record that links each grade back to its rubric and evidence

## Features

### For teachers

- **Today:** class cards with mastery bars, plus the five most urgent retries. The full **retry queue** has its own page, with a Filter & sort menu and removable filter chips.
- **Score:** one-tap 1–4 buttons with keyboard shortcuts (1–4, 0, F, ↑/↓). Standards are grouped under category tabs in a wrapping grid, and each score records its evidence method (observation, product, or test).
- **Separate work habits:** habits of work are recorded beside the mastery grade, not mixed into it.
- **Evidence drawer:** a timeline of attempts for each student and standard, with links to artifacts and feedback. Corrections are logged, not overwritten.
- **Class:** Overview, Groups, and Heatmap sub-tabs, with small groups by standard and downloadable Markdown lesson briefs.
- **Students:** a learner record for each student, a semester progress review, and a **History** tab showing growth over time by course domain.
- **Gradebook:** Scoresheet, Assessments, and **Send to PowerSchool** sub-tabs.
  - Send to PowerSchool produces one PowerTeacher Pro import file per standard, plus quarter and semester .zip bundles.
  - A status line flags any student left out.
  - Course grades and standards-by-student files are in the Export menu.
- **Student supports:** IEP, 504, and multilingual learner (ML) flags and accommodations, never diagnoses.

### For reviewers

| Tool | Key | What it does |
|---|---|---|
| **Comment** | C | Point at any part of the page and leave a note. The dashboard keeps working. |
| **Context panel** | E | Explains the current screen and follows you between screens. Opening an explanation outlines that part of the page. |
| **Guide** | — | Five short tasks with "Show me" links. Can be minimized and dragged to any corner. |
| **Technical details** | — | Shows SMT codes under current levels, an Averaged column in the Scoresheet, all corrections, and the technical columns. |
| **Send feedback** | — | Three quick design questions, with optional extras, then one button copies everything and opens the form. |

### Under the hood

- **Named grading rules:** every rule has a rule ID and a plain-language formula. These appear in the codebook and in every export-log entry:
  - aggregation: `AGG-LATEST-1`, `AGG-HIGHEST-1`, `AGG-CONFIRM-1`, `AGG-RECENTN-1`, `AGG-DECAY-1`
  - conversion: `CNV-ANCHOR-1`
  - level rounding: `LVL-ROUND-1`
  - pass line and pass rules: `PASS-LINE-1`, `PASS-RULE-*`
  - course grade: `CRS-MEAN-1`
- **SMT codebook download (.md/.csv):** field-by-field definitions and a validator. It also includes a draft **K–12 Profile v1** table mapping each part of the code to its K–12 meaning and to source standards (CASE, Ed-Fi, Open Badges 3.0).
- **Reproducible exports:** every download records the app version, policy version, rule IDs, settings, and a SHA-256 fingerprint. **Check** (Settings › Design checks) rebuilds the file and confirms it matches.
- **Design log:** a dated record of what changed in each version, why, what prompted it, and whether the change was AI-assisted. Download it as .md or .csv from Settings › About.
- **Open Badges 3.0 / CLR preview:** a W3C Verifiable Credentials JSON-LD envelope, unsigned and labeled as a preview.
- **Accessibility:** light and dark themes, a color-vision-deficiency mode, reduced motion, text-size settings, and full keyboard scoring. Layouts are tested at 360, 390, 414, 768, and 1440 px.

## The 33-character SMT code

Every score is encoded using the Standardized Mastery Taxonomy adapted from Uranis et al. (2019). The code has a 14-character **competency** half and an 18-character **assessment** half, joined by a hyphen.

```
PHY0101KNW0306-20261015P000123456

PHY  0101  KNW  03  06  -  20261015  P  000123456
│    │     │    │   │   │  │         │  └ Organization ID
│    │     │    │   │   │  │         └ Method
│    │     │    │   │   │  └ Date (YYYYMMDD)
│    │     │    │   │   └ Separator
│    │     │    │   └ Proficiency
│    │     │    └ Decay
│    │     └ Type
│    └ Competency ID
└ Domain
```

| Positions | Field | Length | Example |
|---|---|---|---|
| 1–3 | Domain | 3 | `PHY` |
| 4–7 | Competency ID | 4 | `0101` |
| 8–10 | Type | 3 | `KNW` |
| 11–12 | Decay | 2 | `03` |
| 13–14 | Proficiency | 2 | `06` (Level 3) |
| 15 | Separator | 1 | `-` |
| 16–23 | Date | 8 | `20261015` |
| 24 | Method | 1 | `P`, `A`, or `E` |
| 25–33 | Organization ID | 9 | NCES ID, zero-padded |

**Proficiency mapping:** Level 1 → `02`, 2 → `04`, 3 → `06`, 4 → `08`.

**Organization ID:** the default is the NCES district ID. A UEI is hashed to 9 characters so the code stays 33 characters long. DUNS, which the federal government retired in 2022, is kept only as a labeled legacy option.

The K–12 Profile draft in the codebook documents what each part means for schools; the 33-character string itself is unchanged. The example above uses fictional values.

## How grades are calculated

The dashboard asks how the mastery grade and the averaged grade differ for a student who grows over the term. Take one student whose scores on a single standard go **1 → 2 → 3 → 4**:

| Method | Grade |
|---|---|
| **Mastery grade** (most recent evidence) | **A+ (97%)** |
| Averaged attempts (same conversion table) | B− (80%) |
| Plain points (level ÷ 4 × 100, averaged) | D (63%) |

The default conversion table (`CNV-ANCHOR-1`) is **1→50, 2→72, 3→87, 4→97**. It is marked *"Site decision: confirm with registrar."*

A configurable pass rule prevents a "Not yet" from quietly becoming a passing grade, and a warning chip flags any student at Level 1 who still has a passing letter. Every policy change creates a new policy version, so past exports can always be reproduced.

## Reviewing the preview

If you've been invited to look at the preview:

1. Open the **[design preview](https://suchith95.github.io/smt-dashboard/)** and pick a sample teacher: Physics, Math, or English.
2. Follow the **Guide**, which has five short tasks and takes about 10 minutes:
   - Score a class
   - Open a student record
   - Compare the two grades
   - Export a gradebook file
   - Send your feedback
3. Press **C** (or select **Comment**) to leave a note on anything. Press **E** to open the Context panel.
4. Select **Send feedback**. Answer three quick design questions (or a few more if you have time), then select **Copy everything and open the form**, paste, and submit.

**Feedback is anonymous.** Please don't include your name, your school, or any student information. The questions ask about the tool's design: how clear it is, how easy it is, and which displays explain an idea best.

## Running it yourself

The whole app is one self-contained `index.html` file, with no build step and no dependencies to install.

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO
# Open directly…
open index.html            # macOS
start index.html           # Windows
# …or serve locally
python3 -m http.server 8000   # then visit http://localhost:8000
```

**Deploying to GitHub Pages:** in **Settings → Pages**, set the source to the `main` branch, root folder. The site publishes at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

## Privacy and data

- **Simulated data only.** The demo students are generated. Real-data import is turned off.
- **Nothing leaves your browser** unless you copy or download it. Scores, comments, and the usage log stay in your browser's local storage. There's no server, no accounts, and no analytics.
- **Feedback carries no identity.** The copied feedback contains the version, the phase (`design-preview`), screen labels, Guide progress, your answers, and your comments. It contains no name, school, usage log, export fingerprints, or salts.
- **Per browser.** Data saved in one browser or on one device doesn't appear on another. **Reset demo** clears it at any time.
- **Public link.** GitHub Pages URLs are public. The page is marked `noindex`, but treat the link as shareable.

## Roadmap

| Version | Focus | Status |
|---|---|---|
| v0.45–v0.46 | Core scoring, grading-rule engine, SMT encoder, exports, supports | Done |
| v0.47–v0.47.6 | Preview build and polish: simulated data, Guide, Comment, Context panel, phone layout, per-standard PowerSchool files, growth history | Done |
| **v0.47.7** | **Design preview:** anonymous design-only feedback, Technical details, rule IDs and formulas, design log, K–12 Profile draft | **Current** |
| v0.48 | **Codebook build:** structured K–12 Profile record that generates the 33-character string, CASE/Ed-Fi ID slots, typed organization IDs, a unit-test suite with hand-calculated expected results for every rule, and a codebook export formatted for expert rating | Next |
| v0.49 | **Evaluation build** (after institutional approvals): retrospective comparison with de-identified historical gradebooks, a discrepancy log, usability task mode, and a separate consent-based feedback form | Planned |
| Later | Roster import for live classroom use, registrar view, policy-change dialogs, data migrations | Later |

**Feature freeze:** new work focuses on three parts: the codebook, the translation engine (calculation, conversion, export), and the teacher and registrar screens for those. Other features stay as they are: small groups and lesson briefs, the domain radar, Open Badges export, and History.

## Background

This prototype is being developed as part of doctoral work in educational leadership on connecting competency-based grading with the systems schools already use. It draws on:

- **Taxonomy:** the Standardized Mastery Taxonomy (Uranis et al., 2019), adapted for K–12 and Connecticut mastery-based learning policy (C.G.S. §10-221a).
- **Credential and data standards:** 1EdTech Open Badges 3.0 and the Comprehensive Learner Record (CLR), W3C Verifiable Credentials, CASE, and Ed-Fi.
- **Standards in the demo:** NGSS Physical Sciences, CT CSTA Computer Science, Connecticut Mathematics, and ELA.

**AI assistance:** the code was built with AI assistance (Claude, by Anthropic). The design log records which changes were AI-assisted.

## Citation

If you reference this prototype, please cite:

```
Shantharaj, S. (2026). SMT Mastery Dashboard (Version 0.47.7) [Computer software].
https://suchith95.github.io/smt-dashboard/
```

## License

**All rights reserved** 

---

<sub>Questions or feedback: use the in-app <b>Send feedback</b> button, or open an issue. Please don't include names, schools, or student information.</sub>
