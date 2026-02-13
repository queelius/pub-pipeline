# JOSS Submission Reference

## Sources
- [JOSS Submission Guide](https://joss.readthedocs.io/en/latest/submitting.html)
- [JOSS Review Checklist](https://joss.readthedocs.io/en/latest/review_checklist.html)
- [JOSS Paper Format](https://joss.readthedocs.io/en/latest/paper.html)

---

## Pre-Submission Requirements

### Software Must Have
- [ ] OSI-approved open source license
- [ ] Publicly accessible repository (GitHub, Bitbucket, etc.)
- [ ] Browsable source code without registration
- [ ] Readable issue tracker without registration
- [ ] Allows community issue creation
- [ ] Cloneable without registration
- [ ] Obvious research application
- [ ] Feature-complete, production-ready
- [ ] Comprehensive documentation
- [ ] Automated testing
- [ ] Packaged per language community standards (CRAN for R)

### Development History
- [ ] Minimum 6 months of public development history
- [ ] Evidence of releases, public issues, and pull requests
- [ ] Contributions from individuals beyond original team (encouraged)

### Author Requirements
- [ ] Submitter is major contributor to software
- [ ] Active GitHub account
- [ ] Will participate in review process

## Paper Format: `paper.md`

### Required YAML Frontmatter

```yaml
---
title: 'package: Short description of what it does'
tags:
  - R
  - relevant-tag-1
  - relevant-tag-2
authors:
  - name: First M. Last
    orcid: 0000-0000-0000-0000
    affiliation: 1
  - name: Second Author
    orcid: 0000-0000-0000-0000
    affiliation: "1, 2"
affiliations:
  - name: Department, University
    index: 1
    ror: 00000000  # optional Research Organization Registry ID
  - name: Other Institution
    index: 2
date: "9 October 2024"
bibliography: paper.bib
---
```

### Required Sections

1. **Summary** - High-level functionality for non-specialist audience
2. **Statement of Need** - Research purpose, target audience, relation to other work
3. **State of the Field** - Comparison to existing packages; justify "build vs contribute"
4. **Software Design** - Architecture, trade-offs, design rationale (NEW requirement)
5. **Research Impact Statement** - Evidence of realized or near-term impact (NEW requirement)
6. **AI Usage Disclosure** - Transparent disclosure of generative AI use (NEW requirement)

### Also Required
- Key references with full venue names (not abbreviations)
- Representative past/ongoing projects using software
- Recent scholarly publications enabled by software
- Financial support acknowledgements

### Word Count
- Target: 750-1750 words
- Papers significantly over 1750 words may be asked to shorten

### Citations
- BibTeX format in `paper.bib`
- Parenthetical: `[@key]` renders as "(Author Year)"
- In-text: `@key` renders as "Author (Year)"
- Multiple: `[@key1; @key2]`

### Math
- Inline: `$x$` or `$\sin \frac{\pi}{2}$`
- Display: `$$...$$` on separate line
- Labels: `\label{eq:name}` inside equations
- References: `\ref{eq:name}` or `\autoref{eq:name}`

### Figures
- `![Caption text](path/to/image.png)`
- Must be captioned, alone in paragraph (blank lines above/below)
- Optional sizing: `{height="9pt"}` or `{width="100%"}`

## Reviewer Checklist

### General
- [ ] Source code at stated repository URL
- [ ] OSI-approved LICENSE file present
- [ ] Submitting author made major contributions
- [ ] Author list appropriate and complete
- [ ] Demonstrates clear research impact or scholarly significance

### Development History & Open-Source Practice
- [ ] Evidence of sustained development over months/years
- [ ] Six months public history with releases, issues, PRs
- [ ] Multiple developer commits; community feedback
- [ ] Follows open-source standards (license, docs, tests, releases, contribution pathways)

### Functionality
- [ ] Installation proceeds as documented
- [ ] Functional claims confirmed
- [ ] Performance claims verified (or N/A)

### Documentation
- [ ] Clear problem definition and target audience
- [ ] Installation instructions with dependencies listed
- [ ] Real-world usage examples
- [ ] Core functionality documented (API methods)
- [ ] Automated tests or manual verification steps
- [ ] Contribution, issue reporting, and support guidelines

### Paper Quality
- [ ] Summary clear for non-specialists
- [ ] Statement of Need clearly states problems and audience
- [ ] State of the Field compares to existing packages
- [ ] Software design explained compellingly
- [ ] Research impact statement with evidence
- [ ] AI usage disclosed transparently
- [ ] Well-written, no structural/language issues
- [ ] References complete, properly cited

## AI Usage Policy

### Required Disclosure Must Include
- Specific tools/models used (with versions)
- Where AI was applied (code, paper, documentation)
- Nature and scope of assistance
- Confirmation humans reviewed, validated, and made core design decisions

### Restrictions
- AI cannot be used in author-editor/reviewer conversations (except translation)
- All evaluative decisions must remain human-made
- Non-disclosure can lead to desk rejection, mandatory revisions, or withdrawal

## Post-Acceptance

1. Create tagged software release
2. Deposit repository copy with Zenodo or figshare
3. Obtain DOI from archiving service
4. Update review issue with version number and archive DOI
5. JOSS assigns paper DOI; metadata deposited with CrossRef

## Submission Process

1. Go to https://joss.theoj.org/papers/new
2. Fill out submission form
3. Managing editor creates pre-review issue
4. Associate EiC checks scope
5. Handling editor assigned
6. Two+ reviewers assigned
7. Iterative review (target: 2 weeks for comments, 4-6 weeks total)
8. Author revisions
9. Acceptance and DOI assignment

**No submission or publication fees.**
