# Reference Replacement Procedure

Detailed procedures for the scope-matching reference replacement workflow.
Loaded by Agent C during analysis and generation phases.

## Table of Contents

1. [Identifying Scope-Matching References](#identifying-scope-matching-references)
2. [Searching Target Journal Candidates](#searching-target-journal-candidates)
3. [Replacement Output Format](#replacement-output-format)
4. [Execution Rules](#execution-rules)

## Identifying Scope-Matching References

Identify references added for the previous journal's scope matching (NOT core refs).

**Identification criteria:**
- Published in the previous target journal
- Topic-related but not a core theory/method/benchmark source
- Primarily appears in introduction, related work, or discussion
- Used to demonstrate "this paper fits that journal's scope"
- Not a classic foundational reference
- Not required for theorems, proofs, or experimental comparisons
- Likely added during the previous submission preparation
- Strongly tied to the previous journal's scope

**Output: identification table**

| ID | Reference | Journal | Citation Location | Citation Purpose | Is Scope-Matching? | Replacement Risk |
|----|-----------|---------|-------------------|-----------------|-------------------|-----------------|
| OJ1 | ... | Previous J. | Introduction | Scope alignment | Yes | Low |
| OJ2 | ... | Previous J. | Related Work | Direction relevance | Yes | Low |

If uncertain which references are scope-matching, present the candidate list and ask
the user to confirm. If the user has already specified, do not re-ask.

## Searching Target Journal Candidates

Search the target journal for replacement candidates.

**Priority criteria:**
1. Published in the target journal
2. Topically close to the manuscript (extract themes from the manuscript itself)
3. Methodologically close to the manuscript
4. Application-domain close to the manuscript
5. Published within the last 3–5 years
6. Highly cited or survey articles
7. Naturally supports introduction, related work, or discussion arguments
8. Does not alter the manuscript's core technical logic

**Output: candidate table**

| ID | Reference | Year | Relation to Manuscript | Supported Section | Recommendation |
|----|-----------|------|----------------------|-------------------|---------------|
| TJ1 | ... | ... | ... | Introduction | Strong |
| TJ2 | ... | ... | ... | Related Work | Recommended |

## Replacement Output Format

For each replacement, provide:

```
## Replacement K: OJk → TJk
### Original citation sentence
"... \cite{old_key}."
### Replaced scope-matching reference
[full reference info]
### New target-journal reference
[full reference info]
### Revised citation sentence
"... \cite{new_key}."
### Rationale
[why this replacement reduces scope-matching traces and strengthens target-journal fit]
### Risk
Low / Medium / High. [explanation of impact on argument chain]
### BibTeX update
- Remove or comment out: old_key
- Add: new_key
```

**BibTeX format for new references:**

```bibtex
@article{new_key,
  title={...},
  author={...},
  journal={...},
  year={...},
  volume={...},
  number={...},
  pages={...},
  doi={...}
}
```

If BibTeX info is incomplete, flag: "BibTeX info not fully confirmed; do not write to
final refs.bib without verification."

## Execution Rules

Before user confirmation: output replacement proposals only; do NOT modify manuscript
or .bib files.

After user confirmation:
1. Remove, comment out, or replace previous-journal scope-matching .bib entries
2. Add new target-journal BibTeX entries
3. Update in-text citations
4. Adjust citation sentences to naturally serve target-journal scope
5. Check for uncited references and missing citations
6. Recompile PDF
7. Record in change log

**Final guarantees:**
- Total reference count does not increase unnecessarily
- Only scope-matching references are replaced (not core/theoretical/benchmark)
- Replaced references genuinely come from the target journal
- Replacement citations read naturally
- Original theoretical foundation is preserved
- Cover letter can reasonably argue alignment with target journal's research directions
