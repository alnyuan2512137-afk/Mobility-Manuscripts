# Revision workflow

## Determine exactly what the user wants now

| Request | Action |
|---|---|
| “这句为什么这样写” | Explain the meaning and role. A question by itself leaves the text unchanged. |
| “先梳理思路” | Outline the argument and transition. Do not edit or build. |
| “给我现在的完整文字” | Quote the current passage. Preserve formulas, paragraph breaks, and citation numbers when available. |
| “先给我几个版本，我选了再改” | Draft alternatives in chat. Wait for the selection before editing files. |
| “只改第二段，改完发我，不用编译” | Apply the change to that paragraph and return its full revised text. Skip the build. |
| “只统一用词” | Preserve the content, paragraph order, reasoning, evidence, and references. Change necessary agreement and transitions only. |
| “恢复黑色” | Remove the specified review formatting and retain the approved wording. |
| “恢复上一版” | Restore the specified earlier text within scope. Keep unrelated later work. |
| “重新编译 PDF，其他不动” | Build the current source using the project workflow. Leave the prose unchanged. |

These are examples of intent. Read the whole instruction. “改完给我看” and “先给我看再改” authorize different actions.

## Establish the baseline

Start from the latest user-edited files. Identify the relevant main source, included sections, macros, and bibliography if needed. Read only enough context to understand the target. A rendered PDF may predate a source edit. If asked to reproduce a passage from a named version, use that exact version.

For a review pass, keep the designated comparison text available independently of the working copy. Use a known revision, a prior user file, or a snapshot of the authorized passage. Preserve edits made by the user. When the exact baseline is unavailable, state the limitation and request only what is needed for an exact comparison. Do not label a reconstructed comparison as exact.

## Mark changes without losing edits

1. Compare the final text with the requested baseline. “第一次标色前” means the original unmarked version even after several later revisions. Compare content after ignoring known review wrappers.
2. Mark each changed word or phrase at the requested granularity. Mark a whole sentence only when requested or genuinely rewritten. Include inserted connectors and changed modifiers. Keep unchanged material in its normal style.
3. Follow existing review macros. Keep LaTeX groups balanced and leave structural commands, links, equations, and reference keys intact. Pure deletions have no surviving span to color. Use the agreed deletion convention or report them separately.
4. When accepting edits, remove only the indicated review wrappers. Preserve normal colors, citation styling, and every exception the author asks to keep.
5. For a partial revert, replace only the requested passage. Never reset the whole repository to recover one sentence.

## Build when requested

Honor the specified order if the user wants to inspect wording before any build. Use the existing project command, engine, and bibliography workflow when available. Follow the target venue's template for layout and references.

- Check the log for new errors, unresolved citations, undefined references and layout warnings affecting the edited area.
- Inspect the rendered PDF at its intended reading size when a renderer is available. Check changed pages and any requested page, figure or column targets. Look for clipped labels, missing symbols, crowded headings, misaligned columns and excessive gaps around equations, figures, tables and captions.
- If content moved, check adjacent pages and the order of figures and tables. Verify that affected references use the manuscript's style and resolve to the intended items. Keep repairs within the requested scope.

Return the current output file and the requested text or summary. Distinguish a successful build from visual inspection. If a build is blocked, report what was edited and the concrete blocker. Do not offer an older PDF as the updated output.
