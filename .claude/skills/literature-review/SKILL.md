---
description: Analyze paper summaries to produce a structured literature review with thematic categorization, comparison tables, research gaps, and proposed research questions. Use after reading papers for academic research workflows involving multiple papers on a topic.
---

# Literature Review & Research Gap Analysis

Generate a comprehensive literature review from paper summaries that identifies research gaps and proposes actionable research questions.

## Input

Read ALL paper summaries from `output/summaries/` (or the active project's summaries directory). Also read the `_overview.md` ranking file if it exists.

## Output Format

Write TWO files:

### File 1: `literature_review/review.md`

```markdown
# Literature Review: <Topic>
**Date**: <today's date>
**Papers Analyzed**: <count>
**Objective**: <user's research objective>
```

#### Required Sections

1. **Executive Summary** (1 paragraph)
   - High-level overview of the field, main trends, and state of the art

2. **Thematic Taxonomy**
   - Categorize ALL papers into 4-8 themes/clusters
   - For each theme: name, description, which papers belong, key insight
   - Format as a table: | Theme | Papers | Key Insight |

3. **Chronological Evolution**
   - Timeline of key developments
   - How each paper builds on or diverges from predecessors
   - Identify paradigm shifts and incremental improvements

4. **Comparison Table**
   - Comprehensive table comparing ALL papers across:
   - | Paper | Year | Method | Backbone | Key Innovation | Dataset | Primary Metric | Result | FPS |
   - Sort by year, then by primary metric

5. **Key Findings Synthesis**
   - What techniques consistently improve performance?
   - What design choices are standard vs. controversial?
   - Where do papers agree? Where do they disagree?
   - What are the dominant trends?

6. **Limitations & Open Problems**
   - Systematic list of limitations mentioned across papers
   - Problems that remain unsolved or partially solved
   - Contradictions between paper claims
   - Missing ablations or evaluations

7. **Research Gaps**
   - Specific gaps identified from the literature
   - Each gap must cite 2+ papers as evidence
   - Format:
     ```
     **Gap N: <title>**
     - Evidence: <paper1> shows X, <paper2> shows Y, but no one has tried Z
     - Potential impact: <HIGH/MEDIUM/LOW>
     - Feasibility: <HIGH/MEDIUM/LOW>
     ```

### File 2: `literature_review/research_questions.md`

```markdown
# Proposed Research Questions
**Based on**: Literature review of <N> papers on <topic>
**Date**: <today's date>
```

#### Required Sections

1. **Research Questions** (3-5 questions, ranked by impact × feasibility)
   For each question:
   ```
   ## RQ<N>: <Question>
   
   **Type**: Empirical / Methodological / Theoretical
   **Motivation**: Why this matters (cite specific gaps from review)
   **Hypothesis**: What you expect to find
   **Approach**: High-level methodology to answer this question
   **Required Resources**: Data, compute, baselines needed
   **Expected Contribution**: What this would add to the field
   **Risk Assessment**: What could go wrong
   **Impact**: HIGH / MEDIUM / LOW
   **Feasibility**: HIGH / MEDIUM / LOW
   ```

2. **Recommended Direction**
   - Which RQ to pursue first and why
   - How it builds on existing work
   - What makes it a novel contribution
   - Potential paper title and venue suggestion

## Rules

- Be specific — cite paper titles/IDs when making claims
- Every gap must be supported by evidence from 2+ papers
- Research questions must be testable and scoped (not "make everything better")
- Comparison table must include ALL papers, not just highlights
- If a paper doesn't report a metric, mark it as "N/R" (not reported)
- Prioritize feasibility — prefer questions achievable with standard compute
- Flag if the literature is too narrow to identify meaningful gaps (suggest additional reading)
