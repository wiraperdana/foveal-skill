# FOVEAL Operational Guide and Quality Checklist

Reference templates for the `/foveal` skill. Apply in the same language as the user's request.

## 1. Three-step analogy mapping pattern (complex concepts)

When explaining an abstract mechanism with moving parts, structure the analogy in three ordered steps:

1. **Everyday situation:** Pick a concrete scene readers picture in one or two sentences (such as hospital triage, campers around campfires, or airport security screening).
2. **Cause-and-effect sequence:** Show what happens in that scene when one variable shifts.
3. **Explicit technical mapping:** Pair each concrete object in the analogy directly with its technical term.

Short worked example for **Davies-Bouldin Index (DBI)**:
- Situation: Several camping groups sit around their own campfires in an open field.
- Cause and effect: The tighter each group sits around its campfire and the farther apart the campfires are placed, the cleaner the separation between groups.
- Technical mapping: Average distance to one's campfire is intra-cluster scatter ($S_i$), distance between two campfires is inter-centroid distance ($M_{ij}$), and the averaged worst-case ratio of scatter to separation is DBI (lower values indicate cleaner clustering).

## 2. Dissecting compound statements and exam options

For True/False or cause-and-effect statements, break the evaluation into three explicit parts:
- **Fact clause:** Check whether the first factual claim holds on its own.
- **Causal or consequence clause:** Check whether the second claim holds and whether the stated causal link is valid.
- **Verdict:** State True or False directly from both checks.

For multiple-choice or multi-select questions:
- Prove why each correct option holds from the foundational definition or numerical check.
- State in one crisp sentence why each distractor fails or misstates a condition.

## 3. Concept visualization standards

| Output Medium | Required Format | Quality Rules |
|---|---|---|
| **Markdown or terminal/CLI** | Vertical `mermaid` (`flowchart TD`, `stateDiagram-v2`, or compact `sequenceDiagram` with at most 3 participants) or aligned ASCII schematic | Default to top-down (`flowchart TD`), keep node labels short (max 25 to 30 chars, put details in prose below), limit parallel branches to 2, avoid `flowchart LR` and side-by-side `subgraph` blocks so inline terminal renderers stay under 80 columns and never fall back to raw code. Keep ASCII schematics under 72 chars per line. Quote node labels containing parentheses or punctuation, and avoid HTML tags in Mermaid labels. |
| **Interactive HTML** | Inline `<svg viewBox="...">` inside a styled `.concept-viz` block | Include `role="img"` and `aria-label`, a short title above the SVG, and a 1 to 2 sentence caption below. Exclude `svg` in KaTeX `ignoredTags`. |

## 4. Audit rubric (Audit mode)

When auditing an existing draft, lecture note, or HTML guide, report findings in a compact table with columns `Location`, `FOVEAL Stage`, `Gap Found`, and `Concrete Fix` across these six dimensions:

1. **Foundation completeness:** Are any technical terms, acronyms, or symbols introduced without prior definitions?
2. **Mathematical grounding:** For every formula, are symbol meanings, formula origin or intuition, and a numerical example included?
3. **Analogy fidelity:** Is every everyday analogy mapped explicitly back to technical concepts without distorting accuracy?
4. **Visual presence and terminal fit:** Do abstract mechanisms, flows, or geometries have clean SVG or Mermaid diagrams, and do terminal/CLI Mermaid diagrams use vertical `flowchart TD` with short labels so they render inline under 80 columns?
5. **Comparative clarity:** Are contrasts between two or more methods or metrics summarized in a table?
6. **Honesty and consistency:** Are all numbers grounded in source documents, canonical labels preserved, and limitations stated candidly?
