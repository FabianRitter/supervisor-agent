# lab_thesis: what earlier students learned from Prof. Chng

One folder per thesis. All students share one supervisor (Prof. Chng Eng Siong, NTU), so his comments on earlier theses, and the fixes that passed his review, are the best guide for the next thesis.

| Path | What it holds |
|---|---|
| `duc-tuan/supervisor-log.md` | ASV and speech deepfake detection, finished Nov 2026. ES comments from the writing plan to the final chapters, each with how it was addressed, including before → after text from the thesis git history |
| `fabian/supervisor-log.md` | SSL distillation and model merging for speech and music. Comments from ES, co-supervisor Nancy Chen and chapter reviewer Jeremy Wong (Jan to Apr 2026), with the fix applied |
| `john-dennis-2014/` | `exemplar.md` (structure and model sentences) and the thesis PDF. ES told students to follow John's chapter openings |
| `hu-yuchen-2025/exemplar.md` | Structure of the most recent lab thesis (Ch. 1 figure, review tables, chapter layout). PDF not included |
| `blueprint.md` | Lab standard: thesis, chapter, section and paragraph template built from the John Dennis and Hu Yuchen theses, plus what ES asked for in the logs |

## How the skills use it

- `supervisor-feedback`, `list-of-questions` and `point-form-answers` read every `supervisor-log.md` to calibrate ES's phrasing, severity and the fixes he accepts. The logs are evidence of his habits, never facts about the thesis under review, and are not quoted back to the student as model prose.
- `blueprint.md` is the target shape: `list-of-questions` checks a writing plan against it, `supervisor-feedback` checks chapters against it. Open an `exemplar.md` only for a model sentence.
- Voice is not stored here. The skills match the student's own approved text.

## Adding your thesis (future students)

Create `lab_thesis/<your-name>/supervisor-log.md`. For each comment record: the date, the reviewer, the stage (writing plan, point form, chapter draft), the verbatim quote, a label from the matching skill, and how you addressed it (the change, ideally a short before → after, and the commit). Note comments you did not fully address. When you finish, add any new cross-thesis lesson to `blueprint.md` and to the skills, and add a row above. This repository is public: remove unpublished results and other people's details before you push.
