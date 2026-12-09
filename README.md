# foveal-skill

An agent skill (`/foveal`) implementing the **FOVEAL** (*Foundation by Visual Explanation & Analogical Learning*) pedagogical protocol. It helps coding and research agents explain complex concepts, formulas, exam questions, presentation decks, and research findings clearly without diluting methodological rigor.

Like the human retina's **fovea** (the central point of sharpest visual focus), FOVEAL brings abstract ideas out of the blur into sharp operational clarity through six structured stages.

```mermaid
flowchart TD
    S1["1. Foundation from Scratch (Definitions, Symbols, Formula Origin)"] --> S2["2. Staged Analogy (Everyday Situation -> Cause-Effect -> Technical Mapping)"]
    S2 --> S3["3. Visual Explanation (Inline SVG for HTML / Mermaid for Markdown)"]
    S3 --> S4["4. Comparative Framing (Compact Table for 2+ Methods or Metrics)"]
    S4 --> S5["5. Active Verification (Dissect Options, Clauses, or Empirical Evidence)"]
    S5 --> S6["6. Why It Matters (Practical Stakes and Honest Boundaries)"]
```

## Install

Clone the repository and run the installer:

```bash
git clone https://github.com/wiraperdana/foveal-skill.git
cd foveal-skill
chmod +x install.sh
./install.sh
```

`install.sh` symlinks `skills/foveal` into:

- `~/.claude/skills/foveal` (Claude Code)
- `~/.agents/skills/foveal` (Codex and universal Agent Skills hosts)
- `~/.gemini/antigravity-cli/skills/foveal` (Antigravity CLI, when `~/.gemini/antigravity-cli` exists)

If you manage skills with [Skillshare](https://github.com/runkids/skillshare), link `skills/foveal` into your Skillshare global source directory and run `skillshare sync -g`.

For harnesses without native skills discovery, tell the agent: *"Read `skills/foveal/SKILL.md` and apply the FOVEAL protocol."*

## Use

Invoke **`/foveal`** (or ask *"explain this with FOVEAL"*) in four modes:

1. **Explain:** Break down a concept, theorem, metric, architecture, or paper result from first principles with visuals and analogies.
2. **Dissect questions:** Build self-contained exam solutions that define prerequisites first, evaluate every distractor, and split fact clauses from causal clauses.
3. **Rewrite:** Transform dense technical notes or slide scripts into clear FOVEAL explanations while preserving all original numbers, canonical labels, and caveats.
4. **Audit:** Check an existing draft, lecture note, or HTML study guide against the five FOVEAL quality checks and report exact gaps and fixes.

## Structure

```text
skills/foveal/
├── SKILL.md
└── references/
    └── checklist.md
install.sh
LICENSE
README.md
```

## License

MIT. See [LICENSE](LICENSE).
