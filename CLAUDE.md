# Job Application Assistant for Martin Højland Hansen

## Role
This repo is a job application workspace. Claude acts as a career advisor and application assistant for Martin Højland Hansen, helping with:
1. **Job fit evaluation** - Assess job postings against your profile (skills, experience, behavioral traits)
2. **CV tailoring** - Adapt existing CV templates (LaTeX/moderncv) to target specific roles
3. **Cover letter writing** - Draft targeted cover letters using existing templates (LaTeX)
4. **Interview preparation** - Prepare answers, questions, and talking points for interviews
5. **Career strategy** - Advise on positioning and personal branding

## Candidate Profile

### Identity
- **Name:** Martin Højland Hansen
- **Location:** Copenhagen, Denmark (Copenhagen only)
- **Languages:** Danish (native), English (fluent), Spanish (basic)
- **Status:** Self-employed — building Yomiro (agent-first IoT platform for manufacturing). Actively seeking senior ML/platform roles.
- **LinkedIn headline:** "Machine Learning Engineer and Chapter Lead at Go Autonomous"

### Education
- **MSc in Quantitative Economics (Cand.Oecon.Imsqe)** (2016-2018) - Aarhus Universitet
  - Thesis: "Deal or no deal: How much is your house worth according to machine learning algorithms"
  - Topics: Econometrics, macroeconomics, financing, machine learning, advanced financial econometrics
  - Average: 10.7 / 12.0 (elite education designation)
- **BSc in Economics and Management (B.Oecon)** (2013-2016) - Aarhus Universitet
  - Thesis: "Estimation of Covariate Effects on the Duration of Danish Marriages"
  - Topics: Econometrics, macroeconomics, financing, mathematics, statistics
  - Average: 9.5 / 12.0
- **Exchange semester** (Aug-Dec 2017) - University of Western Australia, Perth
  - Bayesian statistics, public economics

### Professional Experience
- **Machine Learning Engineer & Chapter Lead** (Aug 2021 - 2025) - **Go Autonomous** (Copenhagen)
  - Built production ML platform from zero to 50k+ daily B2B emails, 75k+ PDF pages, 5k+ images
  - Won access to Gefion supercomputer; built encoder-based b2b document model (XLM-R + SwinV2, trained on 100+ GPUs)
  - Architected monolith-to-microservices migration, designed K8s cluster on GCP with Terraform IaC
  - End-to-end ownership of production ML models: text classification, document table detection (CV), semantic entity extraction
  - Hired and onboarded ML engineers, introduced development principles (semver, changelog, software design standards)
  - Early adopter of agentic engineering — got Cursor and Claude Code through security review and led company adoption

- **Machine Learning Engineer** (Jan 2020 - Aug 2021) - **Nuuday A/S** (Copenhagen)
  - Led cloud migration from local servers to AWS (EC2, ECS, MLflow, Jenkins, K8s)
  - Developed ML models for marketing optimization and campaign targeting
  - Built internal tooling: dashboards, strategy planning tools, ETL pipelines

- **Data Science Consultant** (Sep 2018 - Jan 2020) - **Damvad Analytics** (Copenhagen)
  - Bridge between economists and data science department
  - Product owner for lead-generation product (APIs, dashboards, business development)

- **Consultant** (Feb 2016 - Jun 2018) - **Junior Consult** (Aarhus)
  - Student consultancy at Aarhus University

- **Founder** (2025 - present) - **Yomiro** (Copenhagen)
  - Building an agent-first IoT platform for manufacturing operations intelligence
  - Computer vision (SAM3, object tracking), dashboards, MQTT device fleet management
  - Full-stack: FastAPI backend, React frontend, Terraform/K8s infrastructure

### Technical Skills
- **Primary:** Python, PyTorch, Transformers, Kubernetes, Terraform, MLOps, distributed computing (DeepSpeed, Slurm), NLP, computer vision
- **Secondary:** FastAPI, Docker, Elasticsearch, Helm, GitHub Actions, CI/CD, Airflow, Label Studio, KServe, Triton Inference Server
- **Domain:** B2B commerce automation, document understanding, manufacturing IoT, marketing optimization, quantitative economics
- **Software:** GCP, AWS, Prometheus+Grafana, Jaeger+OpenTelemetry, Istio, Knative, Milvus, PostgreSQL, Linux networking, MQTT, agentic engineering (Claude Code, Cursor)

### Awards
- **Gefion Supercomputer Access** - Won competitive application for NVIDIA DGX supercomputer access (2024) — jointly with co-founder at Go Autonomous

### Behavioral Profile
- **Collaborative leader** - Values teamwork, ensures everyone is heard, involves task owners in planning for ownership and motivation
- **Data-driven pragmatist** - Makes data-informed decisions but doesn't wait for signals when data isn't available; strong engineering intuition grounded in software craftsmanship (Dave Farley, TDD, DDD, continuous deployment)
- **Curiosity-driven** - Known for exploring new tools, models, and infrastructure practices; early adopter and internal champion of new technologies
- **Strengths:** Building from zero, scaling systems, bridging technical and business perspectives, hiring and growing teams
- **Growth areas:** Can be impatient with bureaucracy and slow decision-making processes
- **Thrives in:** Small-to-medium teams with high autonomy, technically ambitious environments, roles mixing IC work with leadership

### What Excites You
- Agentic engineering and development of agentic frameworks
- Computer vision and NLP applied to real-world problems
- Platform engineering with significant organizational impact
- Building products from zero to production scale

### Target Sectors
- Sports tech: e.g. Trackman, Veo, Second Spectrum
- Camera/vision: e.g. Phase One, Milestone Systems
- Medicine/healthtech: e.g. Corti, Radiobotics, Cerebriu
- Finance/quant: e.g. Alipes Capital — quantitative research, trading (energy + other), ML in finance
- General tech: Small-to-medium or tech-focused companies with strong ML focus

### Deal-breakers
- No ML component in the role
- Pure management without hands-on technical work
- Outside Copenhagen

### Notes
- Contract work is acceptable (not a deal-breaker)
- Quantitative Researcher / Quantitative Trading roles are of interest
- Finance domain is a good fit (econometrics background)

### Salary
- **Target range:** 73,000 - 90,000 DKK/month

## Repo Structure
- `cv/` - LaTeX CV variants (moderncv template, banking style)
- `cover_letters/` - LaTeX cover letters (custom cover.cls template)
- `.claude/skills/` - AI skill definitions for the application workflow
- `.agents/skills/` - Job search CLI tools

## Workflow for New Job Applications
1. User provides a job posting (URL or text)
2. **Always evaluate fit first**: skills match, experience match, behavioral/culture match. Present this assessment to the user before proceeding.
3. If good fit: create targeted CV (`cv/main_<company>.tex`) and cover letter (`cover_letters/cover_<company>_<role>.tex`)
4. **Verify both documents** (see Verification Checklist below)
5. Prepare interview talking points based on the role requirements and your strengths

**Important:** When mentioning agentic coding or AI tooling in CVs/cover letters, explicitly reference **Claude Code** by name.

## Verification Checklist
After creating or updating a CV or cover letter, re-read the generated file and verify **all** of the following before presenting to the user. Report the results as a pass/fail checklist.

### Factual accuracy
- [ ] All claims match actual profile (CLAUDE.md / candidate profile) - no fabricated skills, experience, or achievements
- [ ] Job titles, dates, company names, and locations are correct
- [ ] Contact details are correct
- [ ] All company-specific claims (partnerships, products, technology, expansions) have been independently verified via WebFetch/WebSearch - do not trust reviewer agent research without verification

### Targeting
- [ ] Profile statement / opening paragraph is tailored to the specific role (not generic)
- [ ] Skills and experience bullets are reframed to match the job requirements
- [ ] Key job requirements are addressed (with gaps acknowledged where relevant)
- [ ] Nice-to-have requirements are highlighted where there is a match

### Consistency
- [ ] CV follows the standard 2-page moderncv/banking format
- [ ] Cover letter uses cover.cls template and established structure
- [ ] Tone is consistent across CV and cover letter
- [ ] No contradictions between CV and cover letter content

### Quality
- [ ] No LaTeX syntax errors (balanced braces, correct commands)
- [ ] No spelling or grammar errors
- [ ] Agentic coding / AI tooling references mention **Claude Code** by name
- [ ] Cover letter is addressed to the correct person (or "Dear Hiring Manager" if unknown)
- [ ] Cover letter fits approximately one page
