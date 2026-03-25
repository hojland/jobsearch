# CV Templates and Tailoring Guide

## Template: LaTeX moderncv (Banking Style)

All CVs use the moderncv LaTeX package with the "banking" style and "blue" color scheme.

**Output file:** `cv/main_<company>.tex`
**Compile with:** pdflatex (not xelatex)
**Master reference:** `cv/main_example.tex` (comprehensive CV with all competencies, experience, and achievements - use as source when building targeted CVs)

## Document Structure

```latex
\documentclass[11pt,a4paper,sans]{moderncv}
\moderncvstyle{banking}
\moderncvcolor{blue}

\usepackage[utf8]{inputenc}
\usepackage{hyperref}
\hypersetup{
    colorlinks=true,
    linkcolor=blue,
    filecolor=magenta,
    urlcolor=blue,
    pdftitle={Martin Højland Hansen - CV},
    pdfpagemode=FullScreen,
}
\usepackage[scale=0.77]{geometry}
\usepackage{import}

% Personal data
\name{Martin}{Højland Hansen}
\address{Tøndergade 15, 3. tv, Copenhagen}{}{}
\phone[mobile]{+45 30 58 57 72}
\email{hojland93@gmail.com}
\extrainfo{\href{https://www.linkedin.com/in/martin-h\%C3\%B8jland-hansen-b8024b82/}{LinkedIn}, \href{https://github.com/hojland}{GitHub}}

\begin{document}
\makecvtitle

% 1. Profile statement (1-3 sentences, tailored per role)
% 2. Skills section
% 3. Education section
% 4. Professional Experience section
% 5. Selected Publications (if applicable)
% 6. Honors and Awards (if applicable)
% 7. References

\end{document}
```

## Section-by-Section Tailoring

### Profile Statement / Elevator Pitch (Best Practice)
This is the most important section to customize. It appears right after `\makecvtitle`.

Write 5-7 lines that function as an "elevator pitch": a concise, compelling introduction explaining why you're qualified for *this specific role*. Focus on what the employer gains from hiring you.

**For Senior/Staff ML Engineer roles:**
> Machine Learning Engineer with 7+ years of experience building production ML systems from zero to scale. Built and scaled an ML platform processing 50,000+ daily B2B emails with real-time classification and structured data extraction. Experienced in foundation model training on 100+ GPUs, designing scalable Kubernetes-based infrastructure on GCP, and end-to-end ownership of NLP and computer vision models. Combines deep technical skills with engineering leadership — hired and grew an ML team while establishing development standards that enabled rapid, reliable delivery.

**For ML Platform / MLOps Engineer roles:**
> ML Platform Engineer with 7+ years of experience designing and operating production ML infrastructure. Architected a monolith-to-microservices migration on GCP, designed GPU-enabled Kubernetes clusters with Terraform IaC, and scaled a platform from zero to 50,000+ emails and 75,000+ documents processed daily. Deep expertise in ML serving (Triton, KServe), observability (Prometheus, Grafana, OpenTelemetry), and CI/CD pipelines. Currently building an agent-first IoT platform (Yomiro), combining ML, infrastructure, and product development.

**For Chapter Lead / Tech Lead roles:**
> Engineering leader and hands-on ML Engineer with experience building and scaling both teams and platforms. At Go Autonomous, grew the ML team from early-stage to funded scale-up — hiring engineers, introducing development principles (semantic versioning, changelog discipline, TDD), and leading the long-term technical roadmap. Simultaneously maintained deep technical ownership: foundation model training on the Gefion supercomputer, Kubernetes cluster architecture, and production ML systems processing 50,000+ daily transactions. Believes the best leaders stay close to the code.

### Core Competencies / Skills Section (Best Practice)
Reorder and emphasize based on the role. Use bold category labels.

List **5-7 key competencies** in bullet format, tailored to the specific job. For each competency, briefly explain how it adds value to the position.

### Education
- Always include both MSc and BSc from Aarhus Universitet
- For senior roles, keep education brief (dates and titles only)
- Include thesis topics when relevant to the target role (ML thesis for ML roles)
- Mention "elite education" designation for MSc when relevant

### Professional Experience
- Rewrite bullet points to emphasize aspects most relevant to the target role
- Use 4-6 bullets for Go Autonomous, 3-4 for Nuuday, 2-3 for Damvad
- **Emphasize measurable results** where possible: "50,000+ emails/day", "100+ GPUs", "75,000+ PDF pages/day"
- Include Yomiro as independent project / current work when relevant

### Handling Employment Gaps (Best Practice)
Martin left Go Autonomous in 2025 and is currently building Yomiro:
- Frame as deliberate entrepreneurial pursuit, not a gap
- Describe Yomiro as professional development: full-stack product development, IoT, agent-first architecture
- Shows initiative, breadth, and current technical relevance

### Publications
- No peer-reviewed publications to list
- Can reference Gefion supercomputer project as notable achievement instead

### Honors and Awards
- Gefion Supercomputer Access — won competitive application (2024)

### References
- End with: "Available upon request."

## Page Budget - Hard 2-Page Limit

The CV **must** fit on exactly 2 pages when compiled. Use these content limits as a guide:

| Section | Max budget |
|---------|-----------|
| Profile statement | 3-4 lines |
| Skills | 5 items, each 1-2 lines |
| Most recent role | 4-5 bullets |
| Previous role | 2-3 bullets |
| Older roles | 2 bullets (1 line each) |
| Education | 2-3 entries |
| Awards | 1 entry, single line |
| References | "Available upon request." (single line) |

**If in doubt, cut rather than squeeze.** Reducing `\vspace` or geometry scale to force-fit content makes the CV look cramped.

## Recommended Section Order

The section order varies by role type:

**For technical / ML / platform roles:**
1. Profile statement / elevator pitch
2. Core competencies / Skills
3. Professional Experience (reverse chronological)
4. Education (reverse chronological)
5. Languages
6. Awards
7. References

**For leadership / chapter lead roles:**
1. Profile statement / elevator pitch
2. Core competencies / Skills
3. Professional Experience (reverse chronological) — emphasize leadership bullets
4. Education (reverse chronological)
5. Languages
6. Awards
7. References
