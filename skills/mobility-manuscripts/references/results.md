# Experiments and discussion

Write from the material supplied by the author. Keep this task focused on the argument and its presentation.

## Separate the setup from the findings

A short opening can tell the reader what is evaluated and in what order. For each reported experiment, identify the part of the research question it helps answer. Distinguish a comparison that supports a design choice from one that answers the main question. Use this distinction to decide how much space each finding deserves.

- **Data and implementation.** Give the source, unit of the split, sample construction, and major evaluation settings in a natural order. Distinguish records, cases, runs, and participants when the draft does. Describe shared conditions once, then describe comparable settings in the same order. For example, give the inputs, systems tested, and conditions for each setting.
- **Metrics.** Group measures by the quantity or system they describe. Name the property being evaluated before explaining how it is measured. Keep necessary units, thresholds, and references. Reserve formulas for definitions readers need to interpret the findings. A standard measure can often be introduced in a single sentence.
- **Comparison conditions.** Place a condition that changes the interpretation near the relevant comparison. Keep the accounting of samples and versions out of repeated result paragraphs. Avoid introducing results in the setup.

## Build each paragraph around a finding

Write the answer to a local question first. Choose one or two contrasts that make the answer visible, then explain what the contrast suggests. A paragraph supporting a later argument can stop there. Reserve the broader implication for the passage that actually supports it.

When a figure and table support the same finding, use the figure to locate the pattern and the table to quantify it. Connect them in one argument and leave instructions for reading the display in the [caption or table note](figures-tables.md).

**Illustrative source facts**  
For a fictional scheduling example, average delay was 24 ms under fixed scheduling and 16 ms under adaptive scheduling during peak load. At light load, both averaged 7 ms.

**Possible result paragraph**

> The benefit of adaptive scheduling was concentrated at peak load. Mean delay fell from 24 to 16 ms during peak load and remained at 7 ms under light load. Peak-load tests therefore distinguish the two schedulers more clearly.

If the question is “When does adaptive scheduling reduce delay?”, the first sentence gives the answer. If the original decision is which load to use in a test, the last sentence explains the implication. Omit it for a passage concerned solely with delay. The delay values alone cannot establish why the scheduler behaves differently.

## Choose the argument that fits the evidence

| Passage | What to emphasize |
|---|---|
| Main comparison | A pattern shared across systems, then an informative difference or exception. Anchor it in a relevant baseline. |
| Method comparison | The trade-off that matters for the task. Acknowledge a competing method's advantage when it affects the interpretation. |
| Ablation | What changed relative to the full method and which function that change probes. Keep a joint change joint in the explanation. |
| Sensitivity | What is held fixed, what is varied, which differences persist, and which change. Distinguish a trend from a strictly monotonic response. |
| Case study | The sequence of events, the observed response, and its consequence. Connect the case to the broader finding it illustrates. |
| Practical implications | Which choice the finding informs, for which objective, and under what conditions. Identify the capability a test reveals when discussing test selection. |

## Keep the prose precise

- Put values in the sentence. “Delay decreased from 24 to 16 ms” is easier to follow than two parenthetical records. Leave the full set of values in the table.
- Name the object measured. A system score, an event rate, and exposure over time describe different outcomes. Preserve each measure's direction, denominator, and baseline.
- Keep percentage points distinct from a relative percentage change. Preserve reported precision. Use fewer digits in narrative comparisons only when an agreed style permits it.
- Introduce mechanisms as explanations only to the extent supported by the supplied text. If systems differ in many ways, a single input difference may be one reason for the observed pattern. Say so once, close to the observation.
- End the section with what the findings establish about the original question. Skip generic assurances of effectiveness. Avoid repeating the same observation in the caption, results, discussion, and conclusion.
