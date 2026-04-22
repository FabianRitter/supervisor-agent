---
name: feedback-revision
description: "Extract reviewer/supervisor comments from an annotated PDF of a thesis chapter or paper and produce precise old-text → new-text revision pairs against the corresponding LaTeX source. Trigger when the user uploads an annotated PDF alongside a LaTeX (.tex) source and asks to address the feedback. Also trigger on phrases such as 'address the feedback', 'tackle the comments', 'revise based on PDF annotations', 'apply the reviewer comments', 'fix the reviewer comments', 'turn the annotations into revisions', 'produce old → new pairs', or when continuing a revision session across chapters/sections (e.g. 'now do Chapter 2 comments'). This is a companion skill to supervisor-feedback: run supervisor-feedback first when the feedback is only in the reviewer's head (i.e. you are simulating the review); run feedback-revision when the feedback already exists as PDF annotations and needs to be applied to .tex."
---

# Thesis Feedback Revision Workflow

This skill extracts reviewer annotations from an annotated PDF and produces targeted old → new text replacements against the LaTeX source, following the conventions of a PhD thesis in engineering.

## When to Use

**Trigger conditions:**
- User uploads a PDF with reviewer highlights, strikeouts, or sticky-note comments alongside a LaTeX source (pasted or uploaded).
- User says things like "address the feedback", "tackle the comments", "revise based on PDF annotations", "fix the reviewer comments".
- User specifies a chapter or section scope (e.g., "now do Chapter 2 comments").

## Step 1: Extract Annotations from the PDF

Use `pikepdf` (available without network) to extract all annotations. Filter for `/Highlight` and `/StrikeOut` subtypes that have non-empty `/Contents`. Ignore `/Link` and `/Popup` subtypes.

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

**Key details:**
- The y-coordinate in the Rect helps locate which paragraph the comment refers to (higher y = higher on page, PDF coordinates are bottom-up).
- Filter by page range to isolate the chapter the user is working on. Use the Table of Contents or page headers in the PDF to determine which PDF pages correspond to which chapter.
- Group comments by page so you can process them top-to-bottom (descending y-value = top of page first).

## Step 2: Map Each Comment to the LaTeX Source

For each extracted comment:

1. **Read the comment text carefully.** The reviewer often suggests replacement wording, flags unclear terminology, or asks for clarification.
2. **Identify the corresponding passage in the LaTeX source.** Use the page number, y-position, and surrounding context from the rendered PDF (available as document images in the context window) to locate the exact sentence or phrase.
3. **If the exact highlighted text is ambiguous from coordinates alone**, cross-reference with the PDF page images and the LaTeX source to confirm which sentence is annotated.

## Step 3: Produce Old → New Revision Pairs

For each comment, produce a revision in this format:

```
**Comment N (page P): "reviewer's comment text"**

**Old:**
\`\`\`
<exact LaTeX text to replace>
\`\`\`
**New:**
\`\`\`
<revised LaTeX text>
\`\`\`
```

### Revision Principles

Follow these rules strictly when writing revisions:

1. **Do not make claims that have not been proved.** Soften definitive language. Use "encourages" instead of "ensures", "may" instead of "will", "has the potential to" instead of "should". The reviewer frequently flags overconfident language (e.g., "too large" → "difficult to deploy", "ensures" → "encourages").

2. **Avoid double em-dashes.** Use commas, periods, or rewrite to avoid them. Prefer plain sentence structure.

3. **Write in proper sentences.** The reviewer repeatedly flags sentence fragments, run-ons, and telegraphic phrasing (marked as "proper sentence"). Convert fragments into full grammatical sentences. Split long sentences that contain multiple independent points.

4. **Avoid informal punctuation in formal prose.** Do not use colons to introduce clauses where a period or conjunction would be more appropriate. Do not use bullet-style lists in running text.

5. **Define terms before using them.** If the reviewer flags that a term is undefined or unclear, either define it in-place or rephrase to avoid the jargon.

6. **Avoid performance numbers in introductory chapters** unless they are essential to the argument. Use qualitative descriptions like "significantly reduced" instead of "reduced by 70%".

7. **Be specific about what, when, and why.** When the reviewer says "remind the reader about X" or "explain what this means", add a brief clause or sentence of context. Do not add lengthy digressions.

8. **Use consistent spelling.** Pick British or American English and stick with it throughout (the reviewer flags inconsistency between "labeled" and "labelled", "modeling" and "modelling").

9. **Use consistent notation.** If the reviewer flags that vectors, matrices, or scalars are not clearly distinguished, follow the thesis convention (bold lowercase for vectors, bold uppercase for matrices, italic for scalars).

10. **Respect the reviewer's suggested wording.** When the reviewer provides explicit replacement text, use it directly or adapt it closely. Do not ignore their phrasing in favour of your own.

11. **Keep the LaTeX compilation-safe.** Preserve all `\cite{}`, `\ref{}`, `\label{}` commands. Do not alter equation labels or figure references unless the comment specifically asks for it.

12. **Minimal diff.** Change only what the comment requires. Do not rewrite surrounding paragraphs. Each old → new pair should be copy-pasteable into a find-and-replace operation on the .tex file.

## Step 4: Present Results

- Group revisions by section (e.g., "Section 1.1: Motivation and Challenges").
- Number each comment sequentially.
- If two comments apply to overlapping text, merge them into a single revision and note both comment numbers.
- If a comment is ambiguous or you cannot confidently locate the highlighted text, flag it to the user and ask for clarification rather than guessing.

## Common Reviewer Shorthands

From experience with this thesis's reviewer (wonghmj), these are recurring patterns:

| Reviewer phrase | Meaning |
|---|---|
| "proper sentence" | The highlighted text is a fragment, run-on, or telegraphic. Rewrite as a grammatically complete sentence. |
| "why upper case?" | Unnecessary capitalisation of a common noun or phrase. Use lowercase. |
| "undefined" | A variable, acronym, or term is used before it is defined. |
| "add reference" | A factual claim needs a citation. |
| "too definitive" / "nothing is ensured" | Soften the language. Use hedging words. |
| "proper sentence" (on equations) | The equation is introduced with a fragment. Write a full sentence that includes the equation. |
| "british spelling" | Spelling inconsistency detected. |

## Edge Cases

- **StrikeOut with empty contents**: This means the reviewer wants the highlighted text deleted. Produce an old → new pair where new is empty or the text is removed and surrounding sentences are joined.
- **Multiple comments on the same sentence**: Merge into one revision. Apply all requested changes.
- **Comment asks for something you cannot verify** (e.g., "cite a paper that shows X"): Flag it to the user as requiring their input. Do not fabricate citations.
- **Comment on a figure or table**: Note it for the user but do not attempt to revise figure/table content unless the LaTeX source for it is provided.

## Session Management

- Work one chapter at a time. Start with annotation extraction for the target chapter's page range.
- After presenting all revisions for a chapter, ask the user if they want to proceed to the next chapter.
- If the user says they already handled some comments, skip those and proceed with the remaining ones.
- If the user corrects your mapping of a comment to text, accept the correction and re-issue the revision.

---

## Integration with Other Skills in This Repo

- **supervisor-feedback** — the *simulated* reviewer. Run this when the student wants feedback that does not yet exist. Run **feedback-revision** instead when the annotations already exist on a PDF and the task is to apply them.
- **academic-writing** — provides the prose rules (hedge table, voice profile) that inform the "New" wording. Reference its section numbers in comments on revisions when the justification is not obvious from the reviewer's own phrasing.
- **list-of-questions** / **point-form-answers** — upstream stages. If the annotated PDF turns out to be a Step-2 plan or a Step-5 point-form (e.g. a supervisor has printed the writing plan and annotated it), hand off to those skills instead of producing LaTeX old → new pairs — there is no LaTeX source to revise at those stages.
