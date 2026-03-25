# Search Queries for Job Scraper

## Search Sites

Primary (Danish job market):
- **jobindex.dk** - largest Danish job board
- **linkedin.com/jobs** - LinkedIn job listings (filter: Denmark / Copenhagen)
- **karriere.dk** - IDA's job board (engineering/science roles)
- **jobfinder.dk** - another major Danish job board
- **akademikernes.dk** - academic union job board

Secondary (company career pages via Google):
- Direct Google searches with `site:` filters for known target companies

## Query Categories

Queries are grouped by priority. Each query should be combined with location terms (e.g. "Copenhagen", "København", "Sjælland", "Hovedstaden") where the site supports it.

### Priority 1: Machine Learning Engineering

These match Martin's strongest and most desired career direction.

```
site:jobindex.dk "machine learning engineer" København
site:jobindex.dk "ML engineer" København
site:jobindex.dk "senior machine learning" København
site:jobindex.dk "staff machine learning" København
site:linkedin.com/jobs "machine learning engineer" Denmark
site:linkedin.com/jobs "senior ML engineer" Copenhagen
site:karriere.dk "machine learning" København
```

### Priority 2: ML Research & Foundation Models

Matches Martin's deep learning and research experience.

```
site:jobindex.dk "machine learning researcher" København
site:jobindex.dk "deep learning" engineer København
site:jobindex.dk "NLP engineer" København
site:jobindex.dk "computer vision engineer" København
site:linkedin.com/jobs "ML researcher" Denmark
site:linkedin.com/jobs "deep learning engineer" Copenhagen
site:linkedin.com/jobs "foundation model" Denmark
```

### Priority 3: ML Platform & MLOps

Matches Martin's strong infrastructure and platform background.

```
site:jobindex.dk "MLOps" København
site:jobindex.dk "ML platform" engineer København
site:jobindex.dk "platform engineer" machine learning København
site:linkedin.com/jobs "MLOps engineer" Denmark
site:linkedin.com/jobs "ML platform engineer" Copenhagen
```

### Priority 4: Tech Lead / Chapter Lead

Matches Martin's leadership experience and interest.

```
site:jobindex.dk "chapter lead" machine learning København
site:jobindex.dk "tech lead" ML København
site:jobindex.dk "engineering manager" machine learning København
site:linkedin.com/jobs "ML tech lead" Denmark
site:linkedin.com/jobs "chapter lead" engineering Copenhagen
```

### Priority 5: Domain-Specific (Sports, Camera, Medicine)

Target companies in Martin's preferred sectors.

```
site:jobindex.dk machine learning (sports OR camera OR medical OR health) København
site:linkedin.com/jobs "machine learning" (Trackman OR Veo OR "Phase One" OR Milestone OR Corti OR Radiobotics) Denmark
"machine learning" site:trackman.com/careers
"machine learning" site:veo.co/careers
"engineer" site:phaseone.com/careers
```

### Priority 6: Broader Technical / Adjacent Roles

Wider net for general technical roles Martin could pivot into.

```
site:jobindex.dk "data scientist" senior København
site:jobindex.dk "AI engineer" København
site:jobindex.dk "infrastructure engineer" kubernetes København
site:linkedin.com/jobs "AI engineer" Copenhagen
site:linkedin.com/jobs "solutions engineer" machine learning Denmark
```

## Location Filter

When evaluating results, verify the job location is within reasonable commute distance:
- **Ideal:** Copenhagen (København), Frederiksberg, Vesterbro, Nørrebro, Østerbro, Amager
- **Acceptable:** Greater Copenhagen (Hellerup, Lyngby, Valby, Vanløse, Hvidovre, Gentofte, Glostrup)
- **Borderline:** Ballerup, Høje-Taastrup, Roskilde (~40-60 min by transit)
- **Too far:** Aarhus, Odense, Aalborg, Malmö, anything requiring relocation

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not yet passed. If a posting date cannot be determined, include it but flag as "date unknown".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape computer vision" -> Priority 2 queries + custom CV-specific queries
- "/scrape platform" -> Priority 3 queries + custom platform-specific queries
- "/scrape leadership" -> Priority 4 queries + custom leadership-specific queries
