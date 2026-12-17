# Captions, tables and layout

Use this guide once the exhibit has a clear purpose. For selecting, drawing or reviewing a figure, use [Designing a research figure](figure.md).

## Introduce an exhibit in the text

Let the prose state the finding. Refer to the exhibit where the reader needs the evidence. The caption should make the element understandable independently.

| Avoid repeating | Prefer when supported |
|---|---|
| As shown in Table II, it can be seen that the delay is lower. | At peak load, the adaptive scheduler reduced the mean delay reported in Table II. |
| Performance improved (Fig. 3). | The gap between the two curves in Fig. 3 widened above half load. |
| Figure 4 shows the overall architecture of the proposed method. | The receiver combines the two estimates before decoding, as illustrated in Fig. 4. |

Use the manuscript's preferred reference form consistently. A compact LaTeX default is `Fig.~\ref{fig:delay}` and `Table~\ref{tab:delay}`. Follow the venue for sentence openings, plural forms, and captions. Use the actual subfigure labels and the project's cross-reference macros. Keep citation links distinct from revision colors.

## Captions

Identify the subject and comparison first. Give the meaning of panels, the controlling condition, and any unusual encoding needed to read the result. For a difference, state the subtraction direction and baseline. For box plots or uncertainty bars, use the supplied definitions. Define which series belongs to which axis when two scales are used. Avoid a second interpretation paragraph in the caption.

**Illustrative caption**

> Delivery delay under fixed and adaptive scheduling. Panels (a) and (b) show light and peak loads, respectively. Each curve gives the mean across receivers.

## Tables for exact comparisons

- Group table columns by meaning. Align numbers and vertically center row labels that span multiple lines. Use one precision per comparable group. Mark best and second-best entries with bold and underline only when requested or already established. Respect the indicated direction and state the convention once.
- Keep the order of paired values explicit. Distinguish a percentage change from a change in percentage points. Do not format a missing measurement as zero.
- Give exact values enough space. Use a wide table or split related groups into aligned panels before shrinking the whole table. Keep units with their headers and method names with their citations.

## When a layout change is requested

- Place the exhibit near the passage that uses it. Check the target column width and the order in which the reader encounters floats. Leave artwork and layout untouched during a prose-only edit.
- Distinguish whitespace inside an image from caption spacing, float placement, or column balancing. Fix the responsible layer locally. Check neighboring pages before changing document-wide spacing. Avoid forcing content into position with large negative skips.
- Preserve float order and labels. When compilation is requested, inspect the affected pages for clipping, missing symbols, excessive gaps, and text too small to read.
