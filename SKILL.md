---
name: journal-resubmission
description: >
  General-purpose academic journal resubmission (换投) assistant. Guides the full
  workflow from one journal to another: official requirements verification, template
  conversion, scope-matching reference replacement, cover letter rewriting, highlights
  generation, blind-review compliance, page-limit checks, and final submission package
  assembly. Uses a 5-agent parallel architecture with two-phase execution (analysis →
  confirmation → generation). Use when: (1) resubmitting a rejected or withdrawn
  manuscript to a new target journal, (2) converting a manuscript between publishers
  (IEEE/Elsevier/Springer/Wiley/MDPI/etc.), (3) user mentions "换投", "resubmit",
  "transfer to another journal", or similar intent.
---

# Journal Resubmission

Systematically resubmit a manuscript from one journal to another. The final deliverable
is a **complete submission-ready file package**, not just advice.

## Core Principles

1. **Official sources only** — All journal requirements (review mode, page limit,
   highlights, cover letter, etc.) must be verified from the target journal's official
   author guidelines, submission system, or publisher pages. Never guess from experience.
2. **Backup before modify** — Always back up original files before any modification.
   Never delete originals.
3. **No fabrication** — Never fabricate references, experimental results, funding
   numbers, ethics statements, data links, or author information.
4. **Scope-matching reference replacement** — Replace only the references that were
   added to match the *previous* journal's scope, not core/theoretical/benchmark refs.
   The count N is determined dynamically, not hardcoded.
5. **Confirm before destructive changes** — Require explicit user confirmation before:
   replacing references, deleting/compressing content, modifying core technical
   statements, generating the final package, or making irreversible changes to blind
   manuscripts or sensitive submission info.
6. **Change log required** — Record all modifications with date, file, location, type,
   and rationale.
7. **Contextual language** — Follow the user's language preference for communication;
   all formal submission materials (manuscript, cover letter, highlights, abstract,
   declarations) must be in English unless the target journal specifies otherwise.
8. **Not a simple template swap** — Evaluate whether the paper's positioning needs
   adjustment for the target journal's scope and recent article style.

## Workflow

```
Phase 0: File Index → Phase 1: Confirm Targets → Phase 2: Requirements Check
→ Phase 3: Gap Analysis → Phase 4: Parallel Analysis (Agents A-D)
→ USER CONFIRMATION GATE → Phase 5: Parallel Generation (Agents A-D)
→ Phase 6: Final Integration (Agent E)
```

### Phase 0: File Index

Scan the project directory and identify all relevant files:

- Main manuscript file (LaTeX/Word)
- Section files, bibliography (.bib), figures/, tables/
- Supplementary material
- Previous journal template files
- Previous cover letter, highlights, response letter
- Previous submission instructions
- Compiled PDF
- Existing anonymous manuscript, title page, or declaration files

If filenames are non-standard, search and infer their purpose. Output a file index
listing each file with its type, inferred purpose, and whether modification is needed.

### Phase 1: Confirm Resubmission Targets

Confirm with the user:

1. Previous journal name
2. Target journal name
3. Publisher (IEEE, Elsevier, Springer, Wiley, AIAA, MDPI, etc.)
4. Article type (Regular Paper, Research Article, Technical Note, Letter, etc.)
5. Current format (LaTeX or Word)
6. Whether target journal template is already available
7. Whether substantive content adjustments are allowed
8. Which references were added for previous-journal scope matching
9. Whether to replace them with target-journal scope-matching references

If the user has already provided this information, do not re-ask.

### Phase 2: Requirements Check

Query the target journal's official author guidelines. Focus on:

- Review mode (single-blind / double-blind / open)
- Whether anonymized manuscript is required
- Whether separate title page is required
- Page/word limits
- Figure/table limits
- Supplementary material requirements
- Whether cover letter is required
- Whether highlights are required
- Whether graphical abstract is required
- Reference format and style
- LaTeX/Word template
- Declaration requirements (COI, funding, data availability, CRediT, ethics)

If official sources conflict, alert the user and prioritize the submission system or
latest author guidelines. If any item cannot be confirmed, mark it as **uncertain**
and note where to verify further.

### Phase 3: Gap Analysis

Compare previous journal vs. target journal requirements:

- Format differences (template, column layout, reference style)
- Anonymity requirement differences
- Page/word limit differences and current manuscript status
- Scope-matching reference differences
- Additional material differences (cover letter, highlights, graphical abstract,
  declarations, supplementary material)

### Phase 4: Parallel Analysis (Phase 1 Execution)

Launch Agents A–D in parallel for analysis tasks. Each agent produces its analysis
document without executing modifications. See [Agent Definitions](#agent-definitions).

**Agent A** → requirements checklist + blind review assessment + page limit assessment
**Agent B** → template conversion plan
**Agent C** → scope-matching reference identification + candidate replacement search
**Agent D** → cover letter analysis + highlights necessity check

After all agents complete, synthesize results and present to the user:

- Completed analysis items
- Risks identified
- Items requiring user confirmation

### USER CONFIRMATION GATE

Present the analysis results and ask the user to confirm:

1. Whether to proceed with identified scope-matching reference replacements
2. Whether to accept proposed template conversion plan
3. Whether to execute page compression if over limit
4. Whether to proceed with cover letter and highlights generation
5. Any other items flagged for confirmation

Do NOT execute any modifications until the user confirms.

### Phase 5: Parallel Generation (Phase 2 Execution)

After user confirmation, launch Agents A–D in parallel for generation tasks:

**Agent A** → anonymization modifications (if double-blind) + page compression (if confirmed)
**Agent B** → template conversion execution
**Agent C** → reference replacement execution
**Agent D** → cover letter writing + highlights writing

Each agent produces its output files. After completion, present a second report:

- Modified files and their changes
- Generated files and their purposes
- Compilation/format check results (for LaTeX: warnings, overfull boxes, missing
  citations, undefined references)
- Remaining issues

### Phase 6: Final Integration (Agent E)

Agent E collects all outputs, performs consistency checks, and assembles the final
submission package. See [Agent E](#agent-e-final-integration) for details.

Present the final submission checklist and file inventory to the user.

## Agent Definitions

### Agent A: Journal Requirements & Compliance

Combines requirement checking, blind review compliance, and page limit assessment.

**Analysis tasks:**
- Check target journal author guidelines from official sources
- Determine review mode and anonymity requirements
- Assess page/word limits against current manuscript
- Identify required vs. optional submission materials

**Generation tasks:**
- Produce anonymization modifications if double-blind is required
- Execute confirmed page compression plan

**Key rules:**
- Self-citation in double-blind manuscripts must be rewritten (e.g., "In our previous
  work [12], we proposed..." → "Previous studies have proposed...")
- Check Word/PDF metadata for author identity exposure
- Never directly compress or delete content without user confirmation

**Output files:**
- `01_journal_requirement_check.md`
- `08_anonymization_check.md`
- `09_page_limit_check.md`

### Agent B: Template Conversion

**Analysis tasks:**
- Determine current manuscript format (LaTeX/Word)
- Identify target journal template
- Plan conversion steps

**Generation tasks:**
- Back up original files
- Migrate content to target template
- Check section, equation, figure, table, reference formatting
- Check compilation errors (LaTeX: overfull boxes, missing citations, undefined refs)
- Verify figure dimensions match single/double column width

**Key rules:**
- Present conversion plan before executing; wait for user confirmation
- Preserve original section logic unless format requirements differ
- Keep LaTeX compilable at every step

**Output file:** `03_template_conversion_log.md`

### Agent C: Reference Replacement

**Core task:** Identify N references added for the previous journal's scope matching
and replace them with N references from the target journal — NOT adding new references
or arbitrarily replacing core/theoretical/benchmark references.

**Analysis tasks:**
- Identify which references were added for previous-journal scope matching
  (clues: from previous journal, in introduction/related work/discussion,
  not core theory/method/benchmark references)
- Search target journal for candidate replacement references
- Verify all candidate references exist with DOI

**Generation tasks:**
- Execute confirmed replacements in .bib and manuscript
- Update in-text citations
- Recompile and verify no missing/undefined citations

**Key rules:**
- Do not replace core theory, classic, or benchmark references unless user explicitly
  requests it
- Each replacement must include: original citation sentence, new citation sentence,
  rationale, risk level, BibTeX update
- Never fabricate references; if BibTeX info is incomplete, flag it
- Total reference count should not increase; replaced refs serve scope-matching only

**Output file:** `04_reference_replacement_plan.md`

For detailed replacement procedures and output formats, see
[reference-replacement.md](references/reference-replacement.md).

### Agent D: Cover Letter & Highlights

**Cover letter tasks:**
- Analyze target journal scope and paper's core contributions
- Analyze how the paper matches the target journal's existing research directions
- Write a target-journal-specific cover letter (not a template swap)
- Include: research question, method innovation, main results, significance,
  journal fit, no simultaneous submission declaration, author consent, COI statement
- For double-blind: cover letter may contain author info; anonymized manuscript must not

**Highlights tasks:**
- First confirm from official sources whether the target journal requires highlights
- If NOT required: do not generate; note this in the output
- If required: find 1 similar article in the target journal, analyze its highlights
  structure (count, length, style, emphasis), then draft new highlights following
  that structure — extract themes from the manuscript itself, do not hardcode
  domain-specific keywords
- Never copy reference article sentences; imitate structure and tone only
- Default length: ≤85 characters or ≤15 words per highlight if no official limit

**Output files:**
- `05_cover_letter_draft.md`
- `06_highlights_reference_analysis.md`
- `07_highlights.md`

### Agent E: Final Integration

**Tasks:**
- Collect all output files from Agents A–D
- Perform consistency checks across all agents' outputs:
  - Journal name consistent throughout
  - Article type consistent
  - Template requirements consistent
  - Blind review assessment consistent
  - Page limit assessment consistent
  - Cover letter, highlights, and manuscript positioning consistent
  - Replaced references are genuinely from target journal
  - No residual previous-journal scope-matching traces or journal name
  - All files form a complete submission package
- Resolve conflicts between agent outputs (present conflict table to user if needed)
- Assemble final submission package directory
- Output final checklist and change log

**Output files:**
- `10_final_submission_checklist.md`
- `11_change_log.md`
- Complete `final_submission_package/` directory

## Output Structure

```
outputs_resubmission/
├── 01_journal_requirement_check.md
├── 02_resubmission_gap_analysis.md
├── 03_template_conversion_log.md
├── 04_reference_replacement_plan.md
├── 05_cover_letter_draft.md
├── 06_highlights_reference_analysis.md
├── 07_highlights.md
├── 08_anonymization_check.md
├── 09_page_limit_check.md
├── 10_final_submission_checklist.md
└── 11_change_log.md

final_submission_package/
├── manuscript/               # main source + compiled PDF
├── blind_review_files/       # anonymized manuscript (if required)
├── title_page/               # separate title page (if required)
├── cover_letter/
├── highlights/               # (if required)
├── graphical_abstract/       # (if required)
├── supplementary_material/
├── declarations/             # COI, data availability, funding, CRediT, ethics
├── checks/                   # all 01-11 check files
└── source_backup/            # original submission files
```

Files not required by the target journal should be omitted from the package, with a
note in the final checklist: "Not required by target journal; omitted."

## Formatting & Style Checks

After template conversion, verify:

- **Title**: fits target journal style, not overly long, no unnecessary abbreviations
- **Abstract**: within word limit, contains problem/method/result/significance
- **Keywords**: correct count, match target journal scope, include core method terms
- **Introduction**: clear background, research gap, contribution statement
- **Discussion/Conclusion**: responds to target journal concerns, avoids overclaiming
- **Figures**: correct column width, readable in grayscale, captions self-contained
- **Tables**: not too wide, correct style (e.g., three-line), legible font size
- **Equations**: sequential numbering, all referenced in text, no overflow
- **References**: correct style, all cited, no duplicates, no fabricated entries,
  scope-matching refs replaced, no residual previous-journal traces

## Conflict Resolution

If agents produce conflicting conclusions (e.g., Agent A says double-blind but
template implies single-blind; page limit assessment disagrees with compiled PDF
page count), pause execution and present the conflict to the user with each agent's
conclusion and the main agent's judgment. Do not proceed with final modifications
until conflicts are resolved.

## Constraints Summary

- Do not modify final manuscript before confirming target journal requirements
- Do not guess review mode, highlights necessity, or page limits from experience
- Do not add unverified references
- Do not confuse "replace N scope-matching references" with "add N new references"
  or "arbitrarily replace core references"
- Do not alter the paper's core technical approach unless user explicitly requests
- Do not output only suggestions — provide directly usable English text for replacements
- Do not write generic/template cover letters — tailor to paper contributions and
  target journal scope
- Do not proceed with compression without user confirmation
- Agent outputs must be reviewed by the main agent for consistency, not simply
  concatenated
- Final deliverable is a complete submission package, not just check reports
