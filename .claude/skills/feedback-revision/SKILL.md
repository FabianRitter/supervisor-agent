---
name: feedback-revision
description: "Extract reviewer or supervisor comments from an annotated PDF of a thesis chapter or paper and produce old-text → new-text revision pairs against the matching LaTeX source (stage 6a). Trigger when the user gives an annotated PDF with its .tex source, or says 'address the feedback', 'tackle the comments', 'revise based on PDF annotations', 'apply the reviewer comments', 'fix the reviewer comments', 'turn the annotations into revisions', 'produce old → new pairs', or continues a session ('now do Chapter 2 comments'). Companion to supervisor-feedback, which simulates a review that does not exist yet."
---

# Feedback Revision (stage 6a)

Paths are relative to this repository's root (three directories above this file).

## 1. Extract the annotations

Use `pikepdf` (no network needed). Keep `/Highlight` and `/StrikeOut` annotations with non-empty `/Contents`; skip `/Link` and `/Popup`.

```python
import pikepdf

pdf = pikepdf.open('<path_to_pdf>')

for page_num, page in enumerate(pdf.pages):
    if '/Annots' in page:
        for annot in page['/Annots']:
            obj = annot.resolve() if hasattr(annot, 'resolve') else annot
            subtype = str(obj.get('/Subtype', ''))
            if subtype in ['/Highlight', '/StrikeOut']:
                contents = str(obj.get('/Contents', ''))
                if contents.strip():
                    rect = obj.get('/Rect', '')
                    author = str(obj.get('/T', ''))
                    print(f"Page {page_num+1} | {subtype} | Author: {author}")
                    print(f"  Comment: {contents}")
                    print(f"  Rect y-range: {float(rect[1]):.0f}-{float(rect[3]):.0f}")
                    print()
```

PDF coordinates run bottom-up, so a higher y is higher on the page: process each page from the highest y down. Restrict to the chapter's page range, found from the table of contents or the page headers.

## 2. Map each comment to the LaTeX

Read the comment, locate the annotated sentence from its page, position and rendered text, and confirm it in the `.tex` source. If the passage is still ambiguous, ask instead of guessing.

## 3. Write old → new pairs

```
**Comment N (page P): "reviewer's comment text"**

**Old:**
<exact LaTeX to replace>

**New:**
<revised LaTeX>
```

1. When the reviewer gives wording, use it or adapt it closely.
2. Change only what the comment asks. Each pair must work as a find-and-replace on the `.tex` file.
3. Keep `\cite`, `\ref`, `\label` and equation labels unless the comment is about them.
4. Write the new text by `academic-writing` §2 and §3: soften unproved claims ("ensures" → "encourages"), proper sentences, no parenthetical dashes, terms defined at first use, the author's spelling and notation. Where a result is claimed (abstract, contributions, chapter summaries) give the number, baseline and corpus instead of "significantly"; keep numbers out of motivation prose.
5. When the comment asks for something you cannot verify ("cite a paper that shows X"), flag it for the author. Never invent a citation.

Merge comments that touch the same text into one pair and list both numbers. Group the pairs by section and number them in order.

## 4. Edge cases

- A StrikeOut with empty contents: delete the struck text and join the surrounding sentences.
- A comment on a figure or table: note it, and revise only if its LaTeX source is given.
- An annotated Step-2 plan or Step-5 point form has no LaTeX to revise: hand off to `list-of-questions` or `point-form-answers`.

## 5. Session

Work one chapter at a time and ask before moving to the next. Skip the comments the user says are done; when the user corrects a mapping, accept it and re-issue the pair. Reviewer shorthands recorded in the lab logs (`lab_thesis/fabian/supervisor-log.md`): "proper sentence" (fragment, run-on, or an equation introduced by a fragment), "why upper case?", "undefined", "add reference", "too definitive" or "nothing is ensured", "british spelling" (inconsistent spelling).
