---
name: kdp-publish
description: "This skill should be used when the user asks to \"publish on KDP\", \"publish my book\", \"Amazon book publishing\", \"Kindle Direct Publishing\", \"self-publish\", \"publish on Amazon\", \"KDP workflow\", \"submit to Amazon KDP\", \"publish to Kindle\", or mentions Amazon/KDP book publishing. It guides the complete workflow for publishing a book through Amazon KDP, handling both technical books and fiction/nonfiction."
---

# KDP Book Publishing Workflow

Orchestrate the full workflow for publishing a book through Amazon KDP (Kindle Direct Publishing): audit the manuscript, craft the listing, prepare files, and submit. This skill coordinates `/kdp-audit` and `/kdp-listing` into a phased pipeline, then walks through the mechanical submission steps on the KDP dashboard.

## Strategy

The recommended publication sequence:

1. **Audit** -- Verify the manuscript meets KDP formatting and content requirements
2. **Listing** -- Craft blurb, keywords, categories, and author bio (the marketing artifacts that determine discoverability)
3. **Prepare** -- Convert manuscript to final format, verify cover specs
4. **Submit** -- Walk through the KDP dashboard, upload files, set pricing, publish

Each phase gates the next. Do not submit a manuscript that fails audit. Do not fill in listing fields on the dashboard without the artifacts from `/kdp-listing`. The user controls the pace -- present the phase map, confirm the plan, and proceed one phase at a time.

## Workflow

### Phase 1: Assess Current State

Determine where the book stands in the pipeline so you can skip completed phases.

**Load user config** (Read tool): Read `.claude/pub-pipeline.local.md` if it exists. Extract the `kdp` section and `author` metadata from YAML frontmatter. If the file is missing, offer to create one from the template at `${CLAUDE_PLUGIN_ROOT}/docs/user-config-template.md`.

**Detect manuscript files** (Glob tool): Search for manuscript files in the project:
- `.tex` files (LaTeX -- technical books)
- `.docx` files (Word -- fiction/nonfiction)
- `.epub` files (eBook source)
- `.md` files (Markdown manuscripts)
- `.pdf` files (final output)
- `.kpf` files (Kindle Create project)

Classify the manuscript type: Technical (LaTeX, math, code), Fiction (chapters, dialog), or General nonfiction.

**Check what already exists** (Glob/Read tools):
- Cover files? (`cover*.jpg`, `cover*.pdf`, `paperback-cover.*`, `full-cover.*`)
- Audit already done? (Look for recent audit report in conversation history or notes)
- Listing artifacts in config? (`kdp.blurb`, `kdp.keywords`, `kdp.categories` populated?)
- Manuscript in final format? (compiled PDF, validated EPUB)

**Present status table** to the user summarizing findings.

**Decision matrix** -- determine where to enter the pipeline:

| State | Next Phase |
|-------|------------|
| No manuscript found | Cannot proceed -- ask user for manuscript location |
| Manuscript exists, no audit done | Phase 2: Audit |
| Audit passed, no listing artifacts in config | Phase 3: Listing |
| Listing artifacts ready, manuscript not in final format | Phase 5: Manuscript Preparation |
| Everything ready, not yet submitted | Phase 6: Cover Preparation or Phase 7: Submit |
| Published, not verified | Phase 10: Post-Publish |

Present the recommended plan and confirm with the user before proceeding.

### Phase 2: Audit

Recommend running `/kdp-audit` (the `kdp-audit` skill) to evaluate the manuscript against KDP requirements.

The audit checks interior formatting, cover specs, metadata completeness, and genre-specific requirements. It produces a structured gap report with Critical / Warnings / Passed sections.

If critical gaps are found:
1. Present the gap report to the user
2. Offer to fix automatable issues (margins, missing front matter, scene break markers)
3. Guide manual fixes (cover creation, content revisions)
4. Re-audit after fixes

**Gate**: The manuscript must pass audit (no critical gaps) before proceeding to Phase 3. Warnings are acceptable but should be noted for later attention.

### Phase 3: Craft Listing

Recommend running `/kdp-listing` (the `kdp-listing` skill) to generate the four marketing artifacts:
- Blurb (book description, max 4000 characters with HTML formatting)
- Keywords (7 keyword phrases for Amazon search)
- BISAC categories (2-3 browse categories)
- Author bio (for the product page and Author Central)

The listing skill reads the manuscript context, consults exemplars, generates drafts, iterates with the user, and saves all artifacts to `.claude/pub-pipeline.local.md` under the `kdp` section.

**Gate**: All four artifacts must be saved to the config before proceeding. Phase 7 reads them from the config during dashboard submission -- if they are missing, the workflow will stall.

### Phase 4: Pre-Order Setup (Optional)

Ask the user whether they want to set up a pre-order before the book is finalized.

**When pre-orders make sense**:
- Fiction launches where Day 1 ranking matters (pre-orders count toward release-day sales rank)
- Books with an existing audience or mailing list to drive early orders
- Series releases where readers of previous volumes will pre-order

**Pre-order mechanics**:
- Available up to 90 days before publication date
- Upload a placeholder manuscript or the final manuscript
- Set publication date and price (can be changed later)
- Final manuscript must be uploaded at least 72 hours before publication date
- If you miss the 72-hour deadline, KDP may block your pre-order privileges for one year

**How to set up**:
1. Create the title on KDP dashboard (see Phase 7 steps 1-6)
2. Choose "Make this book available for pre-order" instead of publishing immediately
3. Set the release date
4. Upload placeholder or final manuscript
5. Complete pricing (Phase 8)

If not using pre-orders, skip to Phase 5.

### Phase 5: Manuscript Preparation

Ensure the manuscript is in final publishable form.

**Format conversion** (Bash tool):

*LaTeX to PDF*:
```bash
cd /path/to/manuscript && pdflatex -interaction=nonstopmode manuscript.tex
```
Run multiple times to resolve cross-references. For books with bibliography: run `pdflatex`, then `bibtex`, then `pdflatex` twice more. Verify: fonts embedded, margins correct, page numbers start after front matter.

*Markdown to EPUB*:
```bash
pandoc manuscript.md -o manuscript.epub --toc --metadata title="Book Title"
```
Validate with `epubcheck manuscript.epub` if available.

*DOCX to PDF* (Bash tool):
```bash
libreoffice --headless --convert-to pdf manuscript.docx
```
Or use Word's built-in PDF export with fonts embedded.

**Final proofread checklist**:
- [ ] Front matter complete (title page, copyright, dedication, TOC)
- [ ] Chapter headings consistent in style
- [ ] Page numbers start after front matter
- [ ] All images/figures embedded and captioned
- [ ] Bibliography/references formatted correctly (if applicable)
- [ ] Back matter complete (acknowledgments, About the Author)
- [ ] No orphan blank pages

### Phase 6: Cover Preparation

Verify cover files meet KDP specifications.

**eBook cover requirements**:
- Minimum 2560x1600 pixels, aspect ratio 1.6:1
- RGB color mode, JPEG or TIFF format, under 50MB
- Title readable at thumbnail size (Amazon search results show small thumbnails)

**Paperback cover requirements**:
- 300 DPI minimum, PDF preferred (flattened layers)
- Full cover = front + spine + back + bleed (0.125" each side)

**Spine width calculation**:
- White paper: `page_count x 0.002252` inches
- Cream paper: `page_count x 0.0025` inches

**Full cover dimensions**:
- Width: `(trim_width x 2) + spine_width + 0.25` inches
- Height: `trim_height + 0.25` inches

**Verify dimensions** (Bash tool): Use `identify -format "%wx%h" cover.jpg` (ImageMagick) or `file cover.jpg` to check actual dimensions against requirements.

Direct the user to the **KDP Cover Calculator**: https://kdp.amazon.com/en_US/cover-calculator

If cover files do not exist, pause and recommend hiring a designer or using KDP Cover Creator (basic built-in tool for simple designs).

### Phase 7: KDP Dashboard Submission

Walk the user through the KDP dashboard "Create a New Title" process. This phase reads listing artifacts from the config (populated by `/kdp-listing` in Phase 3) rather than generating them inline.

**KDP Account Setup** (first-time publishers only):
1. Go to https://kdp.amazon.com and sign in (or create an Amazon account)
2. Complete tax interview (W-9 for US, W-8BEN for international)
3. Add bank account for royalty payments (ACH direct deposit)
4. Verify email address

**Book Details** (step through dashboard fields):

1. **Language and Title**: Select language. Enter title (max 200 chars), subtitle (optional), series name and number (if applicable), edition number (if revised edition).

2. **Author and Contributors**: Use `kdp.pen_name` from config (or `author.name` if no pen name). Add co-authors, editors, illustrators, translators as contributors.

3. **Description**: Paste the blurb from `kdp.blurb` in the config. Verify HTML formatting renders correctly in the preview. If `kdp.blurb` is empty, stop and run `/kdp-listing` first.

4. **Publishing Rights**: Ask the user:
   - "I own the copyright" (original works)
   - "This is a public domain work" (classics, expired copyright)
   - Rights holder confirmation (licensed content)

5. **Keywords**: Enter the 7 keywords from `kdp.keywords` in the config. If empty, stop and run `/kdp-listing` first.

6. **Categories**: Select the BISAC categories from `kdp.categories` in the config. If empty, stop and run `/kdp-listing` first.

7. **Age and Grade Range**: Required for children's books. Optional for YA (select 12-18). Skip for adult books.

8. **Upload Manuscript**: eBook accepts EPUB, DOCX, or PDF. Paperback accepts PDF only (PDF/X-1a:2001 recommended). Wait for conversion (30 seconds to 5 minutes).

9. **Upload Cover**: eBook: single front cover image (JPEG/TIFF). Paperback: full wraparound cover PDF or use KDP Cover Creator.

10. **KDP Previewer**: Review the book in Kindle, tablet, and phone views. Check for text overflow, broken images, TOC links, page breaks, extra blank pages, and font substitution.

**Multi-format coordination** (if publishing both eBook and paperback):
- Create the eBook first, then add paperback as a linked format from the same title page
- Linked formats share a single Amazon product page (one set of reviews, one "Look Inside")
- Ensure metadata matches exactly across formats (title, author, description)
- Cover files are different for each format (front-only for eBook, full wrap for paperback)

### Phase 8: Pricing

These are interactive decisions made during the workflow, not pre-populated from config.

**eBook royalty tiers**:
- **70% royalty**: Price must be $2.99-$9.99. Delivery cost deducted (~$0.10-$0.30 per download based on file size). Best for most books.
- **35% royalty**: Any price $0.99+. No delivery cost. Use for short works, loss leaders, or prices outside the $2.99-$9.99 range.

**KDP Select enrollment**:
- Exclusive to Amazon for 90 days (auto-renews). Cannot sell eBook on other platforms during enrollment.
- Benefits: Kindle Unlimited (readers borrow, you earn per page read), Kindle Countdown Deals, Free Book Promotions.
- Trade-off: No wide distribution (Apple Books, Kobo, Barnes & Noble). Good for debut authors building readership on Amazon. Not ideal if you have existing sales channels elsewhere.

**Genre-aware price recommendations**:
- Fiction eBook: $2.99-$6.99 typical (debut), $4.99-$9.99 (established)
- Nonfiction eBook: $4.99-$9.99 typical
- Technical eBook: $9.99-$29.99 (but 70% royalty caps at $9.99)
- Fiction paperback: $12.99-$16.99 typical
- Technical paperback: $29.99-$49.99 typical

**Paperback pricing**:
- KDP calculates printing cost based on page count, paper type, ink type, and trim size
- Example: 300-page 6x9 on white paper ~ $4.50 printing cost
- Royalty: (list price - printing cost) x 0.60
- Set list price above printing cost + minimum margin

**Territories**: Choose "Worldwide rights" if you hold global rights, or select specific countries.

### Phase 9: Publish

**Final review checklist**:
- [ ] All metadata correct (title, author, description, keywords, categories)
- [ ] Pricing set for all territories
- [ ] Preview reviewed and approved
- [ ] ISBN decision made (KDP-assigned or your own)

**Submit for review**:
- Click "Publish Your Kindle eBook" or "Approve Proof" (paperback)
- Review timeline: 24-72 hours for eBooks, up to 5 business days for paperbacks
- Email notification when the book goes live

**For paperback**: Strongly recommend ordering a proof copy before approving ($5-$10 including shipping). Check print quality, margins, spine alignment, and color accuracy on actual paper. You can order proofs without publishing.

### Phase 10: Post-Publish

After KDP approves the book:

1. **Verify listing**: Search Amazon for the book by title or ASIN/ISBN. Check "Look Inside" preview, category placement, and keyword discoverability. Verify the "Buy" button and Kindle Unlimited enrollment (if applicable).

2. **Author Central setup**: Go to https://authorcentral.amazon.com. Claim the author page, add photo and bio (from `kdp.author_bio` in config), link all books to the profile. Add editorial reviews if available.

3. **Goodreads linking** (optional): Claim the book on Goodreads, import details from Amazon, connect author profile.

4. **A+ Content** (if eligible): Available for KDP Select books or via vendor accounts. Add rich media (images, comparison charts, expanded author bio) to the product page. Increases conversion rate.

5. **Launch promotions** (KDP Select only):
   - KDP Countdown Deals: temporary price reductions with a visible countdown timer
   - Free Book Promotions: up to 5 free days per 90-day enrollment period
   - Both drive downloads and improve ranking during launch window

6. **Ongoing monitoring**: Check KDP sales dashboard for sales, royalties, page reads (KDP Select), and rankings. Monitor reviews. Update manuscript or cover anytime (updates propagate in 24-72 hours).

## Reference Files

For complete KDP requirements, formatting guidelines, exemplar listings, and configuration:
- **`${CLAUDE_PLUGIN_ROOT}/docs/kdp-reference.md`** -- Full KDP formatting requirements, cover templates, metadata guidelines, submission checklist, and pricing calculator reference
- **`${CLAUDE_PLUGIN_ROOT}/docs/kdp-exemplars.md`** -- Blurb examples by genre, keyword strategies, category selection tactics, author bio conventions
- **`${CLAUDE_PLUGIN_ROOT}/docs/user-config-template.md`** -- Template for `.claude/pub-pipeline.local.md` user config file

## Important Notes

- This skill orchestrates the full KDP workflow. Run `/kdp-audit` or `/kdp-listing` independently if you only need a specific step without the full pipeline.
- Pre-orders are optional but recommended for fiction launches where Day 1 ranking matters.
- KDP Select is a 90-day exclusive commitment to Amazon. Decide carefully -- you cannot sell the eBook on other platforms during enrollment.
- KDP is free to use. No submission fees, no publishing fees. Amazon takes a percentage via the royalty split (30% or 65% depending on tier).
- Royalties are paid monthly, approximately 60 days after month-end. Minimum threshold: $100 (direct deposit).
- Paperbacks are print-on-demand. No inventory, no upfront printing costs.
- ISBN is not required. KDP provides a free ASIN for eBooks and offers a free ISBN for paperbacks. Providing your own ISBN is useful if you plan distribution beyond Amazon.
- Manuscript updates post-publication take 24-72 hours to propagate across all Amazon sites.
