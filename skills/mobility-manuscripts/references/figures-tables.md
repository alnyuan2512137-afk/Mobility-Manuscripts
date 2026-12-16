# Figures, tables, and captions

For the division of work between a research overview, a model diagram and an execution loop, start with [planning method figures](methods.md#plan-the-figures-alongside-the-text). Use this guide for their presentation and placement.

## Give each element a distinct job

Use a table for exact comparisons and a figure for trends, distributions, relationships, or event sequences. Decide what a reader should see first. If two elements use the same material, give them different questions to answer. Suggest a change in presentation when asked. Leave artwork and layout untouched during a prose-only edit.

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

## When a layout change is requested

- Judge type and spacing at the final column width. Match the manuscript's font family, label sizes, line weights, and unit style. Prefer fewer labels over smaller text.
- Use consistent axes for comparable panels. Center zero when comparing signed differences where both directions matter. Align panel boundaries, baselines, labels, legends, and repeated images. Use colors and line styles that stay distinguishable in grayscale.
- Keep technical diagrams focused on information flow. Use aligned branches for parallel inputs and reserve visual emphasis for the key interaction. Preserve editable objects in the requested source format. Prefer vector output for line work when supported.
- Group table columns by meaning. Align numbers and vertically center row labels that span multiple lines. Use one precision per comparable group. Mark best and second-best entries with bold and underline only when requested or already established. Respect the indicated direction and state the convention once.
- Distinguish whitespace inside an image from caption spacing, float placement, or column balancing. Fix the responsible layer locally. Check neighboring pages before changing document-wide spacing. Avoid forcing content into position with large negative skips.
- Preserve float order and labels. When compilation is requested, inspect the affected pages for clipping, missing symbols, excessive gaps, and text too small to read.
