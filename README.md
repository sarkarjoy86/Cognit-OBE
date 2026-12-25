# 🎓 Cognit OBE — Desktop Edition

> **Enterprise Outcome-Based Education (OBE) Analytics, Washington Accord / BAETE Accreditation Suite, and AI-Powered Question Paper & Assessment Studio.**

[![Release](https://img.shields.io/badge/Release-v1.0.0-emerald?style=for-the-badge)](https://github.com/sarkarjoy86/Cognit-OBE/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows_10%2F11_(x64)-0078D6?style=for-the-badge&logo=windows)](https://github.com/sarkarjoy86/Cognit-OBE/releases/latest)
[![BAETE Compliance](https://img.shields.io/badge/Accreditation-BAETE_%26_Washington_Accord-blue?style=for-the-badge)](#3-automated-obe-reports--baete-accreditation-intelligence)
[![Exports](https://img.shields.io/badge/Export_Engine-Word_.docx_%7C_Excel_.xlsx_%7C_PDF-orange?style=for-the-badge)](#3-automated-obe-reports--baete-accreditation-intelligence)
[![License](https://img.shields.io/badge/License-Proprietary_%7C_All_Rights_Reserved-red?style=for-the-badge)](LICENSE)

---

## 📦 Download & Installation

Download the latest Windows 64-bit desktop packages from the **[Official Releases Page](https://github.com/sarkarjoy86/Cognit-OBE/releases/latest)**:

| Edition | File Name | Best For |
| :--- | :--- | :--- |
| **Windows Installer (Recommended)** | `Cognit OBE Setup 1.0.0.exe` | Standard installation with Start Menu & Desktop shortcuts, custom install folder, and clean uninstaller. |
| **Portable Single-File** | `Cognit OBE Portable 1.0.0.exe` | Running directly without installation (ideal for USB drives or quick evaluation). |
| **Unpacked Folder Archive** | `Cognit-OBE-v1.0.0-Unpacked-win64.zip` | Extracting and launching `Cognit OBE.exe` directly from an unpacked directory. |

### System Requirements
- **OS:** Windows 10 or Windows 11 (64-bit / x64)
- **RAM:** 4 GB minimum (8 GB recommended)
- **Network:** Active internet connection for institutional cloud sync, database access, and AI services

---

> [!IMPORTANT]
> ### Windows Security / Publisher Verification Notice (Please Read Before Installing)
> **Cognit OBE** is currently distributed as an **unsigned preview/pre-commercial desktop build** while our paid Microsoft / Certificate Authority (CA) Code Signing registration is pending.
>
> Because the executable does not yet carry a commercial digital publisher signature:
> - **Windows Defender SmartScreen** may show *"Windows protected your PC — Unknown publisher"*. You can click **More info → Run anyway** if you trust the download from this official repository.
> - **Windows 11 Smart App Control (SAC)** may display *"Smart App Control blocked an app that may be unsafe — because we could not verify its publisher"*.
>
> **Why does this happen?** This warning is triggered strictly because an unsigned executable lacks a paid Microsoft Code Signing Certificate — **it does not indicate malware or any defect in Cognit OBE**. Once commercial code signing is completed in an upcoming release, all executables will carry a verified publisher signature and launch without warnings.
>
> *(Note for Windows 11 Smart App Control users: Windows 11 only allows unsigned third-party apps to run when Smart App Control is set to Off in **Windows Security → App & browser control → Smart App Control settings**. Please note Microsoft's warning that turning Smart App Control off cannot be reversed without resetting Windows — if you prefer not to change this setting, please use the web version or wait for our upcoming digitally signed release.)*

---

## 📌 Executive Overview

**Cognit OBE** is a unified, all-in-one Academic Operating System built for universities, engineering faculties, and higher-education institutions operating under **Washington Accord** and **BAETE Accreditation Frameworks**.

### 🚀 Ending the Era of Manual Word & Excel in Academia
In conventional university workflows, faculty spend hundreds of hours every semester fighting disconnected manual tools:
- **The Microsoft Word Bottleneck**: Formatting exam papers in Word breaks code indentation, mangles mathematical equations, forces teachers to screenshot diagrams from external websites, and leaves Bloom's Taxonomy & Course Outcome (CO) tagging completely manual and inconsistent.
- **The Microsoft Excel Fragility**: Computing OBE attainment in spreadsheets causes broken formulas (`#REF!`, `#VALUE!`), missed student rows during add/drop periods, distorted retake averages, and zero longitudinal tracking across semesters.

### 🌐 One Unified Academic Ecosystem
**Cognit OBE** replaces fragmented Word and Excel workflows with a single desktop & cloud-synced platform covering the entire academic lifecycle:
1. **Smart Course & Roster Workspace**: Active/Previous/Completed semester filtering, Theory & Sessional (Lab/IDP) separation, 12×12 CO-PO mapping, automated "Best 3 of 4" Class Tests, and stylized Excel exports.
2. **AI Question Paper Studio & Assessment Rubrics**: Rich text exam authoring with native KaTeX math, an integrated **CS Diagram Studio**, a **Code Snippet Editor with Output Analyzer**, AI-assisted Bloom's Taxonomy (**C1–C6**) & CO verification, similarity detection, and automated **5-Column Assessment Rubrics** exported directly to Microsoft Word (`.docx`).
3. **Accreditation-Grade Attainment & CQI Engine (BAETE Criteria 3 & 9)**: Real-time direct & indirect attainment, full-cohort heatmaps, Course-Level CQI Action Reports, Batch CQI Faculty Review & Meeting Minutes, automated **Self-Assessment Reports (SAR)**, **SWOT Analysis**, and **Student PO Recommendation Transcripts**.
4. **Institutional Document Suite**: One-click print-ready **PDF**, native **Microsoft Word (`.docx`)**, and stylized multi-sheet **Excel (`.xlsx`)** exports.
5. **Administrative Governance Portal**: Multi-role institutional administration, bulk Excel roster onboarding, batch migration & demotion audit trails, and CO-PO matrix approval governance.

---

## 👨‍🏫 1. Teacher Workspace & End-to-End Academic Workflow

The **Teacher Dashboard** guides educators through four structured academic phases aligned with institutional accreditation workflows:

```mermaid
graph TB
    subgraph Phase1 ["1. Curriculum & Roster Setup"]
        Overview["Course Overview\n(Specifications, Action Center & Timeline)"]
        COPO["12x12 CO-PO Matrix\n(Washington Accord Alignment & Proposals)"]
        Roster["Student Table & Roster\n(Continuous Marks, Best-3 CTs, Excel Import/Export)"]
    end

    subgraph Phase2 ["2. Exam Engineering & AI Authoring"]
        Assessments["Assessment Management\n(Modular Cards, Inline Mapped COs)"]
        Archives["Question Archives\n(Historical Paper Bank & Reuse Folders)"]
        Editor["AI Question Paper Studio\n(Bloom/CO AI, KaTeX, CS Diagrams & Code)"]
        Rubrics["AI Rubrics Studio\n(Automated 5-Column Criteria & Word Export)"]
    end

    subgraph Phase3 ["3. Grading & Attainment Engine"]
        Marks["Dynamic Marks Spreadsheet\n(Inline CO Selectors, Unfair Means Presets)"]
        Attainment["Attainment Engine\n(Pass % & Target KPI Threshold Sliders)"]
    end

    subgraph Phase4 ["4. Accreditation CQI & Outcomes"]
        DirectWord["Direct CO/PO Word Report\n(Embedded Charts, Legends & 1-Page Layout)"]
        CourseCQI["Course-Level CQI Report\n(BAETE Criteria 3 & 9 Loop Closure + Word/PDF)"]
        BatchCQI["Batch CQI Faculty Review\n(Criterion 9 Minutes, WA Clusters + Word)"]
        PORec["PO Recommendation System\n(Longitudinal Competency & Gap Deficits)"]
        Surveys["Student Course Surveys\n(Management, Analytics, Feedback, Evaluation)"]
    end

    Overview --> COPO
    COPO --> Roster
    Roster --> Assessments
    Assessments --> Editor
    Editor --> Rubrics
    Archives -.->|Clone & Reuse Past Qs| Editor
    Editor --> Marks
    Marks --> Attainment
    Attainment --> DirectWord
    Attainment --> CourseCQI
    Attainment --> BatchCQI
    Attainment --> PORec
    Surveys -.->|Indirect CO Scores| Attainment
    CourseCQI --> PORec
    BatchCQI --> PORec
```

### Key Teacher Workspace Capabilities
- **Smart Semester Filtering**: Instantly switch between **Active Semester**, **Previous Semester**, and **Completed Semesters** with intelligent **Term** and **Year** filters, cleanly separating **Theory Courses** and **Sessional (Lab / IDP) Courses**.
- **Remember Email on Sign In**: Conveniently remembers your email address on your computer across sessions and logouts.
- **Course Overview, Action Center & Timeline**: Tracks credit hours, batch/section metadata, pending marks deadlines, assessment status badges (**Assigned** / **Evaluated**), and a chronological activity timeline.
- **Interactive 12×12 CO-PO Mapping Matrix**: Maps Course Outcomes (**CO1–CO12**) against all 12 Washington Accord Program Outcomes (**PO1–PO12**) with formal proposal submission for departmental approval.
- **Continuous Assessment & Lab/Sessional Suite**: Automated **Best 3 of 4 Class Tests**, makeup/Extra CT replacement mapping, Sessional/Lab component scaling with automatic ceiling rounding, and Integrated Design Project (IDP) group management.
- **Dynamic Marks Entry Spreadsheet**: Fast keyboard-driven grid (`Enter`, `Tab`, arrow keys), draft auto-recovery, question-by-question or total-marks modes, and resilient zero-score / disciplinary preset handling.
- **Interactive Attainment Threshold Sliders**: Real-time adjustment of **Target Pass Marks (%)**, **CO Target KPI (%)**, and **PO Target KPI (%)** with live **Attained / Not Attained** indicators.

---

## 🤖 2. AI Question Paper Studio & Assessment Rubrics

The built-in **AI Question Paper Studio** replaces Microsoft Word with an academic authoring workspace powered by AI verification, semantic search, and technical typesetting tools.

```mermaid
sequenceDiagram
    autonumber
    actor Teacher as Educator / Teacher
    participant Studio as AI Question Paper Studio
    participant AIEngine as Neural AI & Bloom Verifier
    participant GenAI as Generative AI Assistant

    Teacher->>Studio: Opens Question Paper Studio
    Note over Studio,AIEngine: 1. Real-Time Reference Question Suggestions
    Teacher->>Studio: Types a new exam question
    Studio->>AIEngine: Matches against uploaded course reference notes
    AIEngine-->>Studio: Displays relevant reference questions with similarity %

    Note over Studio,AIEngine: 2. AI Bloom's Taxonomy & CO Verification
    Teacher->>Studio: Highlights question & clicks "Verify AI Tag"
    Studio->>AIEngine: Analyzes question against syllabus Course Outcomes
    AIEngine-->>Studio: Suggests Cognitive Level (C1–C6) & Target CO
    Studio-->>Teacher: One-click inline [COx→Cy] tag insertion

    Note over Studio,GenAI: 3. Automated 5-Column Assessment Rubrics
    Teacher->>Studio: Clicks "Generate Assessment Rubrics"
    Studio->>GenAI: Synthesizes 4-Tier Rubrics (Exemplary to Beginning)
    GenAI-->>Studio: Generates formatted rubrics table
    Studio-->>Teacher: Exports official Microsoft Word (.docx) Rubrics

    Note over Studio,GenAI: 4. CS Diagrams, Code Snippets & Math
    Teacher->>Studio: Opens AI Assistant (OBE Tools) Drawer
    Teacher->>GenAI: Generates CS Diagram / Code Block / Data Table / Math
    GenAI-->>Studio: Inserts crisp vector diagrams, code & KaTeX equations
```

### What Educators Can Do Inside the Studio
- **AI Cognitive & CO Tagging**: Automatically suggests **Bloom's Taxonomy Cognitive Levels (C1 Remember – C6 Create)** and aligned **Course Outcomes (CO1–CO12)** with one-click inline tagging.
- **Exam Paper Similarity Analyzer**: Scans draft questions against current-semester papers and historical archives to prevent accidental question duplication and ensure exam novelty.
- **Real-Time Reference Question Suggestions**: Upload course notes or question banks and receive instant live question suggestions while drafting.
- **AI Assessment Rubrics Studio**: Automatically decomposes exam questions and sub-parts into accreditation-ready **5-column, 4-tier rubrics** (*Exemplary, Proficient, Developing, Beginning*) with one-click **Microsoft Word (`.docx`)** export and formal signature blocks.
- **CS Diagram Studio**: Create crisp vector **Trees** (BST, AVL, B-Tree, Heap), **Graphs**, **DFA/NFA State Machines**, and **Flowcharts** directly inside the editor — no external websites or blurry screenshots.
- **Code Snippet Editor & Output Analyzer**: Preserves indentation and syntax formatting for **C, C++, Java, Python, and Pseudocode** while simulating execution output for output-prediction questions.
- **Native KaTeX Math & Table Builder**: Visual mathematical equation composer and structured data/truth table generator.
- **AI Text Refinement**: Highlight any question to **Improve, Shorten, Elaborate, Summarize, Fix Grammar, Change Tone/Style, or Translate**.

---

## 📈 3. Automated OBE Reports & BAETE Accreditation Intelligence

Engineered in strict alignment with **BAETE (Board of Accreditation for Engineering and Technical Education)** manuals (**ACC-MAN-00-F** through **ACC-MAN-06-F**) and **Washington Accord** criteria.

```mermaid
flowchart TD
    subgraph Inputs ["Verified Academic Data"]
        Continuous["Continuous Assessment Marks (CTs, Assignments, Labs)"]
        Exams["Term Examination Marks (Question-Level COs)"]
        Surveys["Student Course Surveys (Indirect Feedback)"]
        KPIs["Configured Target Pass % & KPI %"]
    end

    subgraph Reports ["7-Tab Automated OBE Reports"]
        T1["1. Course Overview\nAttainment Charts, Contribution Bars & Heatmaps"]
        T2["2. Self-Assessment Report (SAR)\nCriterion 3 Synthesis & Word Export"]
        T3["3. AI SWOT Analysis\nStrengths, Weaknesses, Opportunities & Threats"]
        T4["4. Section / Combined Batch Attainment\n16 Metrics, Grade Spread, Top & At-Risk Lists"]
        T5["5. Individual Student Analysis\nPer-Student CO & PO Attainment Profile"]
        T6["6. Comparative Analysis\nMulti-Student Overlay Charts"]
        T7["7. Mapping Details\nComplete CO-PO Credit & Contribution Matrix"]
    end

    subgraph Exports ["Official Institutional Deliverables"]
        Word["📄 Microsoft Word (.docx) Reports & CQI Action Plans"]
        Excel["📊 Stylized Multi-Sheet Excel (.xlsx) Workbooks"]
        PDF["📑 Print-Ready PDF Reports"]
    end

    Continuous --> Reports
    Exams --> Reports
    Surveys --> Reports
    KPIs --> Reports
    Reports --> Word
    Reports --> Excel
    Reports --> PDF
```

### Accreditation Highlights
- **Unified Weighted-Mean PO Aggregation**: Computes Program Outcome attainment strictly from measured, mapped Course Outcomes so unassessed COs never distort metrics.
- **Course-Level CQI Action Reports (BAETE Criterion 9.2)**: Automatically flags underperforming COs/POs, synthesizes AI-assisted pedagogical remediation plans, sets next-semester closing-the-loop targets, and exports official **Word (`.docx`)** and **PDF** reports.
- **Direct CO/PO Single-Page Word Reports**: Exports publication-ready institutional documents with embedded charts, crisp legends, and dual signature blocks.
- **Stylized Multi-Sheet Excel Workbooks**: Color-coded student CO heatmaps with frozen headers and preserved roll numbers.

---

## 🎯 4. Student PO Recommendation & Batch CQI Governance

Evaluates true engineering competency across all **12 Washington Accord Program Outcomes** over a student's entire 4-year degree while empowering Department Heads and IQAC committees with batch-level CQI governance.

```mermaid
graph TB
    subgraph Records ["4-Year Longitudinal Academic Records"]
        Hist["Completed Courses Across Semesters"]
        Marks["Verified Direct & Indirect Assessments"]
        Cohort["Graduating Batch Roster (Regular vs. Retake)"]
    end

    subgraph Engine ["PO Recommendation & Batch CQI Suite"]
        subgraph Individual ["Individual Student Profiling"]
            Profile["12-PO Longitudinal Radar & Bar Profile"]
            Eligibility["Dual Eligibility Check (CGPA & PO Threshold)"]
            Gaps["Critical Competency Gap Alerts & Career Guidance"]
        end

        subgraph Batch ["Whole-Batch BAETE Criterion 3 & 9 Review"]
            Clusters["Washington Accord 3-Cluster Breakdown\n(Technical, Modern Practice, Professional)"]
            Tiers["4-Tier Stratification\n(Exemplary, Competent, Developing, At-Risk)"]
            Minutes["AI Batch CQI Diagnosis & Faculty Meeting Minutes"]
        end
    end

    subgraph Outputs ["Official Outputs"]
        Transcript["📑 Official Student PO Competency Transcript (PDF)"]
        MeetingDoc["📄 Departmental Batch CQI Meeting Minutes (.docx)"]
    end

    Hist --> Individual
    Marks --> Individual
    Hist --> Batch
    Marks --> Batch
    Cohort --> Batch
    Individual --> Transcript
    Batch --> MeetingDoc
```

- **Regular vs. Retake Cohort Isolation**: Prevents cross-batch retake students from distorting regular graduating batch accreditation figures.
- **Dynamic Course Filter Simulation**: Toggle individual courses on/off to simulate curriculum impact on batch PO attainment.
- **AI Batch CQI Meeting Minutes**: Generates formal departmental review meeting minutes with root-cause diagnosis, remediation timelines, and Word (`.docx`) export.

---

## 📋 5. Student Course Survey & Evaluation Suite

```mermaid
graph LR
    SM["1. Survey Management\n(26-Item Bank & Public Links)"] --> SA["2. Survey Analysis\n(Likert Breakdown & Indirect COs)"]
    SA --> SFR["3. Student Feedback Report\n(Perception Synthesis)"]
    SA --> CET["4. Course Evaluation by Teacher\n(AI-Assisted Faculty Self-Evaluation)"]
    SA -.->|20% Indirect Weight| Blend["Blended Attainment\n(80% Direct + 20% Indirect)"]
```

- **Tokenized Public Survey Links**: Students submit anonymous 5-point Likert feedback from any phone or laptop without creating accounts.
- **Automated Indirect Attainment**: Automatically blends indirect survey attainment with direct exam attainment.

---

## 🛡️ 6. Administrative Management & Governance Portal

```mermaid
graph TD
    Admin["Institutional Admin Portal"] --> Teachers["Faculty Management\nAccounts, Status Monitor & Password Reset"]
    Admin --> Sessions["Academic Sessions\nActive Semester Control & Archiving"]
    Admin --> Batches["Batch & Student Governance\nBulk Excel Import, Migration & Retakes"]
    Admin --> Courses["Master Course Directory\nLive Search, Credits & Master COs"]
    Admin --> Offerings["Course Offerings\nFaculty Assignment & Section Setup"]
    Admin --> Requests["CO-PO Governance\nApprove/Review Teacher Mapping Proposals"]
```

- **Multi-Role Administration**: Granular administrative controls for institutional departments and coordinators.
- **Master Course Directory Search**: Instant live search by course code or title.
- **Bulk Excel Roster Onboarding & Batch Migration**: Standardized disciplinary/academic demotion presets with immutable historical audit trails.

---

## 📄 License & Commercial Inquiries

**Cognit OBE** is proprietary software. All rights are reserved under [LICENSE](LICENSE).  
Source code is maintained in a private repository. This public repository serves exclusively for official desktop releases, documentation, and authorized evaluation.

*© 2026 Cognit OBE (Joy Sarkar & Development Team). All Rights Reserved.*
