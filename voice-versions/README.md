# Voice Versions

This folder preserves alternative voice variants of the skills so the supervisor
can compare them side-by-side and pick a preferred register. Only
`list-of-questions` currently has multiple voice variants; the other skills
(`supervisor-feedback`, `academic-writing`, `point-form-answers`,
`feedback-revision`) have a single voice.

The **active** version used by Claude Code is the file at
`.claude/skills/list-of-questions/SKILL.md`. The files in this folder are
reference snapshots, not loaded by the agent.

## list-of-questions

| File | Register | Figures | Active? |
|---|---|---|---|
| `list-of-questions/v1-terse-ES-register.md` | Telegraphic, mirrors ES's email style. "Not acceptable: a paragraph of prose explaining why balance matters." | Flags missing figure placeholders as `NO-FIGURE-CUE` (SHOULD-FIX). | No |
| `list-of-questions/v2-clearer-figures-as-suggestions.md` | Clear and specific. A terse one-liner is fine when self-explanatory; a two-sentence explanation is fine when the rule is non-obvious. | Does not flag missing figures. Adds a constructive `## Figure Suggestions` section that proposes where figures would help. | **Yes** |

### Differences at a glance

1. **Tone.** v1 treats deviation from ES's bullet-only register as a bug; v2 allows expository comments when the student would benefit from the reason behind a rule.
2. **Figures.** v1 flags any section without a figure placeholder as a `SHOULD-FIX` defect. v2 removes the `NO-FIGURE-CUE` label entirely and introduces a new constructive `Figure Suggestions` pass that proposes candidate figure slots based on the section structure. No severity is attached to suggestions — the student can accept, modify, or ignore them.
3. **Pass structure.** v1 has four passes (Structural → Section-by-section → Bullet-level → Summary Verdict). v2 has five (Structural → Section-by-section → Bullet-level → **Figure Suggestions** → Summary Verdict).

### How to switch between voices

To activate v1, copy it over the current active file:

```bash
cp voice-versions/list-of-questions/v1-terse-ES-register.md \
   .claude/skills/list-of-questions/SKILL.md
```

To restore v2:

```bash
cp voice-versions/list-of-questions/v2-clearer-figures-as-suggestions.md \
   .claude/skills/list-of-questions/SKILL.md
```

### Sample reviews under each voice

The `revisions/` folder at the repo root stores sample reviews of real student
documents produced under each voice. Use these for side-by-side comparison when
choosing a preferred register. See `revisions/README.md` for the index.
