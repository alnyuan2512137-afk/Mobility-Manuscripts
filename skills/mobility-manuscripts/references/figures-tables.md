# Captions, tables and layout

Use this guide once the exhibit has a clear purpose. For selecting, drawing or reviewing a figure, use [Designing a research figure](figure.md).

## Divide the work between prose, figures and tables

Use the text to explain a mechanism or state a finding and its significance. Let the figure show the relationships and the table supply exact comparisons. The caption tells readers how to read the display. If several elements repeat the same information, keep it where readers need it and retain enough context to interpret each display on its own.

Refer to the figure or table where its evidence supports the statement. Select the contrast that matters for the argument. Leave the complete series of values in the table.

| Avoid repeating | Prefer when supported |
|---|---|
| As shown in Table II, it can be seen that the delay is lower. | At peak load, the adaptive scheduler reduced the mean delay reported in Table II. |
| Performance improved (Fig. 3). | The gap between the two curves in Fig. 3 widened above half load. |
| Figure 4 shows the overall architecture of the proposed method. | The receiver combines the two estimates before decoding, as illustrated in Fig. 4. |

Use the manuscript's preferred reference form consistently. A compact LaTeX default is `Fig.~\ref{fig:delay}` and `Table~\ref{tab:delay}`. Follow the venue for sentence openings, plural forms, and captions. Use the actual subfigure labels and the project's cross-reference macros. Keep citation links distinct from revision colors.

## Figure captions

Open with a short description of the subject. Add only what the reader needs to interpret the figure. Let its complexity determine the length. Use the manuscript's terms and check each statement against the actual artwork.

| Figure | What to explain |
|---|---|
| Research framework | Identify the research question, the challenges and how the study addresses them. If the panels already spell out the question and challenges, name their roles briefly and give more space to what the study does. |
| Network architecture | Trace the inputs through the key mechanism to the output. Explain what the central module does with the information it receives. |
| Method workflow | Describe how the main steps connect. For a branch or feedback loop, clarify which operation runs next and what it updates. |

Read the draft beside the figure. Cut repetitions of labels, legends and settings that are already clear. Keep any detail whose omission would change the reading, such as the baseline and subtraction order for a difference. If a visual convention is ambiguous, use the supplied definition or flag the missing information to the author. Omit procedures absent from the artwork and leave interpretation of the findings to the text.

**Illustrative caption**

> Delivery delay under fixed and adaptive scheduling. Panels (a) and (b) show light and peak loads, respectively. Each curve gives the mean across receivers.

## Table captions and notes

Use a concise noun phrase for the title. Name the quantity or task and the comparison or condition that distinguishes the table from its neighbors. Keep definitions and calculation details out of the title.

Add a note only when a reader needs help interpreting an abbreviation, a nonstandard metric definition, a symbol or a statistical convention. Explain a shared convention at its first relevant use. Repeat it when the table would otherwise be ambiguous or the venue requires it. Omit routine procedural details and definitions already clear from the headings or Methods.

**Illustrative title and optional note**

> Delivery delay by scheduling policy and network load
>
> Each receiver contributes equally to the mean, regardless of its packet count.

The note matters if readers might otherwise assume that each packet has equal weight. Use the aggregation rule supplied by the author.

## Tables for exact comparisons

- Group related metrics under a shared heading. When the same conditions recur across metrics, give each condition a labeled subcolumn in a consistent order. Keep units with their headers and method names with their citations.
- Start with equal widths for comparable subcolumns within each group. Allow more room for groups with longer values or greater precision. Align numbers consistently, keep comparable values at the agreed precision and center labels vertically across the rows they span.
- Use spacing or rules permitted by the template to separate labels from measurements, distinguish groups and set off summary rows. Place each divider midway between the adjacent columns. Keep a spanning heading centered over its own columns.
- Apply the established convention for highlighting results consistently. Check the direction of each metric and the set of rows being compared. Distinguish relative percentages from percentage points and missing measurements from zero.
- For a crowded table, simplify repeated headings, use the available page width or split the comparison into aligned panels before reducing type size.

## When a layout change is requested

- Place the exhibit near the passage that uses it. Check the target column width and the order in which the reader encounters floats. Leave artwork and layout untouched during a prose-only edit.
- Distinguish whitespace inside an image from spacing around equations and captions, float placement or column balancing. Fix the responsible layer locally, respecting the venue template. Check neighboring pages before changing document-wide spacing. Avoid forcing content into position with large negative skips.
- Preserve float order and labels. For a compiled manuscript, follow the [final page checks](revision.md#build-when-requested).
