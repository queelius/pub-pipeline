# r-pub-pipeline

A Claude Code plugin for automating the R package publication pipeline: **CRAN → JOSS → JSS**.

## Skills

| Skill | Command | Purpose |
|-------|---------|---------|
| CRAN Audit | `/cran-audit` | Audit package against CRAN Repository Policy |
| JOSS Audit | `/joss-audit` | Evaluate against JOSS reviewer checklist |
| JOSS Draft | `/joss-draft` | Draft `paper.md` and `paper.bib` for JOSS |
| Pub Pipeline | `/pub-pipeline` | Orchestrate the full publication workflow |

## Usage

```
# Audit your R package for CRAN readiness
/cran-audit

# Check JOSS submission requirements
/joss-audit

# Draft a JOSS paper
/joss-draft

# Full publication pipeline
/pub-pipeline
```

## Installation

```bash
# Install from local path
claude /install /path/to/r-pub-pipeline
```

## Prerequisites

- R with `devtools`, `covr`, `testthat` installed
- `deets` CLI (for author metadata — optional)
- `gh` CLI (for GitHub checks)
- Active R package project with `DESCRIPTION` file

## Reference Documents

The `docs/` directory contains comprehensive reference material:
- `cran-reference.md` — CRAN Repository Policy and submission checklist
- `joss-reference.md` — JOSS requirements and reviewer checklist
- `joss-exemplars.md` — Real JOSS R package paper examples

## License

MIT
