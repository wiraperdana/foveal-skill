---
name: foveal
description: Apply the FOVEAL (Foundation by Visual Explanation & Analogical Learning) pedagogical protocol to explain concepts, theories, formulas, exam questions, presentation decks, or research findings from scratch using clear definitions, mapped everyday analogies, concept visualizations (ASCII diagrams in terminal/chat, inline SVG in HTML), comparative tables, and explicit verification of options or evidence. Use when explaining complex topics, dissecting exam items, rewriting dense drafts for clarity, auditing pedagogical materials, or when the user invokes "FOVEAL".
---

# FOVEAL (Foundation by Visual Explanation & Analogical Learning)

Guide learners and readers from zero assumptions to sharp operational understanding while preserving full technical and methodological rigor. Always match the user's language (for example, Indonesian or English).

**FOVEAL** is a descriptive operational label for this workflow. Define its full expansion on first mention for new readers, and never attach a fabricated literature citation to the acronym.

## Choose the right mode

Infer the mode directly from the user's request without delaying the primary answer:

1. **Explain:** Unpack a concept, formula, algorithm, metric, or research result using all six FOVEAL stages.
2. **Dissect questions & worked tutorials:** For any exam item, worked calculation, or step-by-step problem tutorial, always open with the **four-part problem frame**: (a) state the complete question verbatim with its input table/matrices, (b) list everything given (*Known / Diketahui*) with explicit symbols, (c) state every target goal or question asked (*Asked / Ditanyakan*), and (d) solve step by step where **each step pairs a visualization (inline SVG in HTML, or <=72-col ASCII diagram in terminal) side-by-side with its mathematical derivation** (symbolic formula first, then substituted numbers). Also explain why each distractor fails and separate fact clauses from causal clauses on compound or True/False statements.
3. **Rewrite:** Rework dense technical notes, documentation, or presenter scripts into FOVEAL structure while preserving 100% of verified numbers, canonical names, and uncertainty boundaries.
4. **Audit:** Inspect a draft, slide deck, or HTML guide against the five FOVEAL quality gates and return a structured list of concrete gaps and targeted fixes.

## Six-stage FOVEAL procedure

Read [references/checklist.md](references/checklist.md) for the three-step analogy template, fact/cause dissection pattern, ASCII/SVG diagram standards, and audit rubric.

1. **Build the foundation from scratch (Foundation).** Make every explanation self-contained. Define all technical terms, component names, and mathematical symbols before introducing formulas, metrics, or procedural steps. For mathematical concepts and numerical worked steps, include the mathematical intuition, symbol meanings, formula origin, and **always state the general symbolic formula explicitly before plugging in numbers** at every calculation step. For worked problem tutorials, always present **Full Problem -> Known (Diketahui) -> Goal / Asked (Ditanyakan)** explicitly before the synchronized step-by-step solution.
2. **Bridge with staged analogies (Analogical Learning).** Anchor abstract mechanisms in familiar everyday situations. For multi-part concepts, build the analogy in three ordered steps: state the everyday situation, trace its cause-and-effect sequence, and map each element of the analogy explicitly back to its technical counterpart so readers see both the insight and the boundary of the analogy.
3. **Visualize the structure (Visual Explanation).** Add a concise concept visualization for any abstract mechanism, pipeline, architecture, or geometry. For chat and terminal/CLI replies, always render a clean **ASCII diagram** inside a fenced `text` block (maximum **72 characters per line**, using aligned boxes `+---+` and arrows `-->` / `v`) so every terminal displays it intact without width-overflow fallbacks; avoid Mermaid in terminal replies unless explicitly requested. For HTML outputs, produce clean inline `<svg>` diagrams. For standalone Markdown docs viewed on GitHub or graphical viewers, ASCII or Mermaid may be used as appropriate.
4. **Frame alternatives side by side (Comparative Framing).** Whenever two or more methods, metrics, models, or concepts are contrasted, include a compact comparison table showing core definitions, direction of improvement (for metrics), trade-offs, and when to use each option.
5. **Verify options, clauses, or evidence (Active Verification).**
   - For multiple-choice, checkbox, or True/False items: explain why the correct option holds and why each distractor fails, separating factual claims from causal claims explicitly.
   - For research, engineering, or presentation guides: anchor explanations directly to real source numbers, empirical evidence, worked examples, or spoken phrasing grounded in actual documents.
6. **State why it matters and hold honest boundaries (Why It Matters).** Always explain why the point matters for real decisions. State assumptions, limitations, and uncertainties candidly. Plain language goes hand in hand with full methodological honesty.

## Adapt cleanly to the target medium

- **Chat explanations, lecture notes, and presenter guides:** Apply all six stages in full. Use clean ASCII diagrams (max 72 chars per line inside a `text` fence) in terminal/chat replies, and inline SVG in HTML.
- **Interactive HTML study portals and exam simulations:** Include a standalone foundational block before formulas, inline SVG visuals per abstract concept, comparison tables for contrasting methods, full distractor dissection, and tool guidance (such as spreadsheet formulas) when relevant.
- **Academic manuscripts (journals and conferences):** Keep rigorous definitions, symbol clarity, scientific diagrams, comparative tables, and verified citations mandatory. Include everyday analogies only when the target venue's conventions permit them.

## Quality gate before delivery

Verify all five checks before returning the output:

1. **Self-containment check:** A reader opening this explanation cold understands every term and symbol without hunting through earlier pages.
2. **Order check:** Definitions and symbol meanings appear before formulas, code, or evaluation numbers; worked problem tutorials follow **Full Problem -> Known -> Asked -> Synchronized Visual + Math Steps** strictly.
3. **Analogy mapping check:** Every piece of an everyday analogy maps explicitly back to a real technical term.
4. **Visual and table check:** Abstract flows or geometries include a visual diagram, and every comparison of two or more items includes a summary table.
5. **Accuracy and clarity check:** Sentences are direct and affirmative, canonical terminology matches the source material, and every number or limitation is stated honestly without invented citations.
