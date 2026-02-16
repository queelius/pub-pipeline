---
name: kdp-publish
description: "This skill should be used when the user asks to \"publish on KDP\", \"publish my book\", \"Amazon book publishing\", \"Kindle Direct Publishing\", \"self-publish\", \"publish on Amazon\", \"KDP workflow\", \"submit to Amazon KDP\", \"publish to Kindle\", or mentions Amazon/KDP book publishing. It guides the complete workflow for publishing a book through Amazon KDP, handling both technical books and fiction/nonfiction."
---

# KDP Book Publishing Workflow

Guide the complete workflow for publishing a book through Amazon KDP (Kindle Direct Publishing). This skill covers manuscript preparation, cover creation, metadata setup, pricing strategy, and the submission process for both eBooks and paperbacks.

## Workflow

### 1. Load User Config

Read `.claude/pub-pipeline.local.md` if it exists (Read tool). Extract the `kdp` configuration section and `author` metadata from YAML frontmatter:

```yaml
kdp:
  pen_name: null                       # if different from author.name
  publisher: null                      # imprint name, if any
  categories: []                       # BISAC category codes
author:
  name: "Author Name"
  email: "author@example.com"
  bio: "Brief author bio"
```

If the file is missing, inform the user and offer to create one from the template at `${CLAUDE_PLUGIN_ROOT}/docs/user-config-template.md`.

### 2. Assess Current State

Before proceeding, evaluate the manuscript's readiness:

**Recommend running `/kdp-audit` first** if the user hasn't already. This skill provides detailed formatting validation.

**Quick assessment** (if audit not run yet):
- Manuscript format: LaTeX, DOCX, EPUB, Markdown, or PDF
- Manuscript type: Technical (math/code), Fiction, or General nonfiction
- Cover status: Does cover art exist? (Check for `cover*.jpg`, `cover*.pdf`)
- ISBN status: Will user provide ISBN or use KDP's free ASIN/ISBN?

If critical gaps exist (manuscript not formatted, no cover, compilation errors), address those before proceeding to KDP submission.

### 3. Manuscript Preparation

Ensure the manuscript is in final publishable form.

**Format conversion** (if needed):

**LaTeX to PDF** (Bash tool):
```bash
cd /path/to/manuscript && pdflatex -interaction=nonstopmode manuscript.tex
```
Run multiple times to resolve cross-references. Verify PDF quality: fonts embedded, margins correct, page numbers start after front matter.

**Markdown to EPUB** (Bash tool):
```bash
pandoc manuscript.md -o manuscript.epub --toc --metadata title="Book Title"
```
Validate EPUB: `epubcheck manuscript.epub` (if epubcheck is installed).

**DOCX to PDF** (via Word or LibreOffice):
- Use built-in PDF export with fonts embedded
- Or convert via Bash: `libreoffice --headless --convert-to pdf manuscript.docx`

**Final proofread checklist**:
- [ ] Front matter complete: title page, copyright, dedication (optional), TOC
- [ ] Chapter headings consistent
- [ ] Page numbers start after front matter
- [ ] No typos in TOC or index
- [ ] All images/figures embedded and captioned
- [ ] Bibliography/references formatted correctly
- [ ] Back matter complete: acknowledgments, About the Author, Other Books

### 4. Cover Preparation

Verify cover meets KDP specifications.

**eBook cover requirements**:
- Minimum resolution: 2560×1600 pixels
- Aspect ratio: 1.6:1 (portrait, height 1.6× width)
- Color mode: RGB
- Format: JPEG or TIFF, <50MB
- Title readable at thumbnail size (Amazon search results)

**Paperback cover requirements**:
- Resolution: 300 DPI minimum
- Color mode: CMYK for print (or RGB PDF)
- Format: PDF preferred (flattened layers)
- Full cover = front + spine + back + bleed

**Spine width calculation**:
- White paper: `page_count × 0.002252` inches
- Cream paper: `page_count × 0.0025` inches
- Example: 300-page book on white = 300 × 0.002252 = 0.6756 inches

**Full cover dimensions**:
- Width: `(trim_width × 2) + spine_width + 0.25` inches (0.125" bleed each side)
- Height: `trim_height + 0.25` inches (0.125" bleed top/bottom)
- Example for 6×9 book with 300 pages on white paper:
  - Width: (6 × 2) + 0.6756 + 0.25 = 12.9256 inches
  - Height: 9 + 0.25 = 9.25 inches

**KDP Cover Calculator**: Direct the user to https://kdp.amazon.com/en_US/cover-calculator to verify dimensions.

If cover files don't exist, pause workflow and recommend hiring a designer or using KDP Cover Creator tool.

### 5. KDP Account Setup

**Guide to account creation** (first-time publishers):
1. Go to https://kdp.amazon.com
2. Sign in with Amazon account (or create one)
3. Complete tax interview (W-9 for US authors, W-8BEN for international)
4. Add bank account details for royalty payments (ACH direct deposit)
5. Verify email address

**Tax interview**: Required by IRS for royalty reporting. Collect:
- Legal name
- SSN/EIN (US) or tax ID (international)
- Address
- Certify tax status (individual, company, non-US)

**Payment setup**: Royalties paid monthly ~60 days after month-end. Minimum threshold: $100 (direct deposit) or $10 (check, for some countries).

### 6. Book Creation Walkthrough

Step through the KDP dashboard's "Create a New Title" process.

**Step 1: Language and Title**:
- Language: Select primary language
- Book title: Max 200 characters, descriptive but not keyword-stuffed
- Subtitle: Optional, max 200 characters
- Series: If book is part of a series, enter series name and number
- Edition number: Use for revised editions (e.g., "2nd Edition")

**Step 2: Author and Contributors**:
- Author name: Use real name or pen name (from config: `kdp.pen_name` or `author.name`)
- Contributors: Add co-authors, editors, illustrators, translators
- If using a pen name, decide if you want Amazon Author Central page under pen name or real name

**Step 3: Description**:
- Max 4000 characters
- HTML formatting supported: `<b>`, `<i>`, `<u>`, `<br>`, `<ul>`, `<li>`
- Start with hook (1-2 sentences)
- Include "What readers will learn" or "What happens in the story"
- End with author credentials or call-to-action
- Tip: Use Amazon's "Enhanced Typesetting" preview to test HTML

**Step 4: Publishing Rights**:
- "I own the copyright" (for original works)
- "This is a public domain work" (for classics, expired copyright)
- "This is not a public domain work and I hold the necessary publishing rights" (for licensed content)

**Step 5: Keywords and Categories**:
- **Keywords**: Up to 7 keywords or phrases (2-3 words each). Think: what would readers search for?
  - Use config: `kdp.categories` as starting point
  - Avoid spam (no repetition of title words, no misleading terms)
  - Example for technical book: "Python machine learning", "data science tutorial", "AI programming guide"
- **Categories**: Select up to 2 BISAC codes during setup (can request 3rd via KDP support)
  - Browse BISAC codes: https://bisg.org/page/bisacedition
  - Example: "Computers > Programming > Artificial Intelligence"
  - For fiction: Genre + subgenre (e.g., "Fiction > Science Fiction > Space Opera")

**Step 6: Age and Grade Range** (if applicable):
- Required for children's books
- Optional for YA (select "Young Adult" and specify 12-18)

### 7. Pricing Strategy

**eBook pricing**:
- **70% royalty**: Price must be $2.99-$9.99 (USD). Available in most countries. Delivery cost deducted (typically $0.10-$0.30 per download based on file size).
- **35% royalty**: Any price $0.99+. No delivery cost. Use for short books or books outside $2.99-$9.99 range.
- KDP Select (Kindle Unlimited): Enroll for 90 days (auto-renews). Exclusive to Amazon. Earn royalties based on pages read. Recommended for debut authors.

**Paperback pricing**:
- KDP calculates printing cost based on: page count, paper type (white/cream), ink (black/color), trim size
- Printing cost example: 300-page 6×9 book on white paper = ~$4.50
- Set list price: Must be above printing cost + minimum royalty margin
- Royalty: (List price - printing cost) × 0.60 (60% of profit after printing)
- Example: $14.99 list price - $4.50 printing = $10.49 × 0.60 = $6.29 royalty per sale

**Pricing tools**:
- Use KDP's Pricing Calculator: https://kdp.amazon.com/en_US/help/topic/G200634560
- Consider market: Technical books $29-$49, Fiction $9.99-$14.99, Novellas $2.99-$4.99

**Territories**:
- Choose "Worldwide rights" if you hold rights globally
- Or select specific countries if you've licensed rights elsewhere

### 8. Upload and Preview

**Upload manuscript**:
- eBook: Upload EPUB, MOBI, DOCX, or PDF
- Paperback: Upload PDF only (PDF/X-1a:2001 recommended for best results)
- Wait for conversion (30 seconds to 5 minutes)

**Upload cover**:
- eBook: Upload single front cover image (JPEG/TIFF)
- Paperback: Upload full wraparound cover PDF OR use KDP Cover Creator (basic tool for simple designs)

**Use KDP Previewer**:
- KDP provides online previewer for eBooks (shows Kindle, tablet, phone views)
- Check for formatting issues: text overflow, broken images, TOC links, page breaks
- For paperbacks, order a proof copy ($5-$10 including shipping) — highly recommended before publishing

**Common issues to check**:
- Images too large or too small
- Fonts not embedded (can cause substitution)
- Broken hyperlinks in TOC
- Extra blank pages
- Chapter headings cut off

Fix issues by re-uploading corrected manuscript. No limit on revisions before publishing.

### 9. Publish

**Final review**:
- Double-check all metadata: title, author, description, keywords, categories
- Verify pricing in all markets (different currencies)
- Review preview one more time
- Check ISBN: KDP-assigned or your own?

**Submit for review**:
- Click "Publish Your Kindle eBook" or "Approve Proof" (for paperback)
- KDP review: 24-72 hours typical (up to 5 business days for paperbacks)
- You'll receive email when book goes live

**What KDP reviews**:
- Cover quality (readable, no blurry images)
- Content guidelines (no prohibited content)
- Metadata accuracy (title matches manuscript, description not misleading)
- Page quality (paperback only — margins, bleed, print quality)

### 10. Post-Publish

**Verify listing** (after approval):
1. Search for your book on Amazon.com (use exact title or ISBN/ASIN)
2. Check "Look Inside" preview is correct
3. Verify categories and keywords display as expected
4. Test "Buy" button or Kindle Unlimited enrollment

**Update Author Central**:
- Go to https://authorcentral.amazon.com
- Add author bio, photo, blog feed
- Link your book to your author profile
- Add editorial reviews (if any)

**Link Goodreads** (optional but recommended):
- Claim your book on Goodreads.com
- Import book details from Amazon
- Add author profile and connect with readers

**A+ Content** (if eligible):
- Available for books in KDP Select or via vendor account
- Add rich media: images, comparison charts, author bio section
- Increases conversion rate by showcasing content

**Marketing and updates**:
- KDP Countdown Deals (temporary discounts for KDP Select books)
- Free promotions (up to 5 days per 90-day KDP Select period)
- Update manuscript: Re-upload revised manuscript anytime (takes 24-72 hours to propagate)
- Update cover: Change cover anytime, no re-review required (unless substantial change)

## Reference Files

For complete KDP requirements, formatting guidelines, and troubleshooting:
- **`${CLAUDE_PLUGIN_ROOT}/docs/kdp-reference.md`** — Full KDP formatting requirements, cover templates, metadata guidelines, submission checklist, and pricing calculator reference

## Important Notes

- **KDP is free**: No submission fees, no publishing fees. Amazon takes a percentage of royalties (30% or 65% depending on royalty plan).
- **Royalties paid monthly**: ~60 days after month-end. Minimum threshold: $100 (direct deposit).
- **Print-on-demand**: Paperbacks printed only when ordered. No inventory, no upfront costs.
- **72-hour review**: Typical review time. Can be longer during holiday seasons.
- **Updates propagate slowly**: Manuscript updates take 24-72 hours to appear on all Amazon sites (.com, .co.uk, .de, etc.).
- **KDP Select exclusivity**: If enrolled, cannot sell eBook on other platforms (paperback can be distributed elsewhere).
- **ISBN not required**: KDP provides free ASIN for eBooks, free ISBN for paperbacks. You can provide your own ISBN if desired (useful for distribution beyond Amazon).
- **Content guidelines**: No plagiarism, no prohibited content (hate speech, pornography without appropriate categorization). Public domain works require verification.
