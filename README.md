<a name="top"></a>

<p align="center">
  <strong>English</strong> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="assets/readme/cover.svg" width="100%" alt="Mobility Manuscripts">
</p>

<p align="center"><strong>An editing skill for engineering researchers.</strong></p>

<p align="center">
  <a href="#install"><img src="assets/readme/install.svg" height="28" alt="Install"></a>&nbsp;
  <a href="skills/mobility-manuscripts/SKILL.md"><img src="assets/readme/skill.svg" height="28" alt="Skill instructions"></a>&nbsp;
  <a href="tests/editorial-cases.md"><img src="assets/readme/examples.svg" height="28" alt="Example tasks"></a>&nbsp;
  <a href="LICENSE"><img src="assets/readme/license.svg" height="28" alt="MIT license"></a>
</p>

**Mobility Manuscripts helps you turn technical notes into a paper organized around a research question.** Bring a rough outline, a diagram that is hard to explain, or a paragraph that overstates a result. You can ask for a diagnosis before any file is changed.

The examples draw on transportation, vehicles, and communications. Discuss the paper in Chinese or English. The skill keeps the manuscript in its original language unless you request a change.

[Try a worked example](#walkthrough) · [Figure gallery](#gallery) · [Check a claim](#evidence) · [Choose an editing task](#tasks) · [Install](#install)

## 🧭 How the research question shapes the paper

<p align="center">
  <img src="assets/readme/research-question.svg" width="100%" alt="Research Background → Research Gap → Research Question → Challenges → Proposed Framework → Experiments → Findings → Implications. The findings answer the research question. The implications inform the original decision.">
</p>

<p align="center"><a href="assets/readme/research-question.svg">SVG</a> &nbsp;·&nbsp; <a href="assets/readme/research-question.pptx">Editable PowerPoint</a></p>

The question determines what counts as an answer. If the paper asks *when* a method helps, a single overall score leaves the question open. If it asks *why*, a ranking alone cannot explain the mechanism. The eight steps describe the argument, not eight required headings.

<a name="walkthrough"></a>

## ⚡ From rough notes to a Methods section

**“The controller updates every 10 seconds.”** Does it choose a different bus to wait for, or reconsider how long to wait for the same bus? The distinction changes the method, the diagram and the code a reader might write.

After installation, copy this fictional example into a new session. No manuscript or dataset is needed.

```text
$mobility-manuscripts
At scheduled departure, a bus can wait up to 60 s for a connecting bus.
Only buses expected within that window qualify. If none qualify, depart.
Choose the bus with the most transferring passengers. Keep that choice.
Every 10 s, update its expected arrival time. Depart when the transfer
is complete, the forecast passes the original deadline, or time runs out.
Plan the Methods section, draft the feedback paragraph, and sketch the figure.
Do not invent a prediction model or edit any files.
```

### A possible outline

| Subsection | What the reader learns |
|---|---|
| **A. Problem formulation** | What information is available at scheduled departure? The 60 s limit applies to the entire wait. |
| **B. Connection selection** | Which buses qualify, how is one chosen, and what happens if none qualify? The output is the identity of one bus. |
| **C. Holding and departure** | Which information changes every 10 s? The decision to wait is revisited, but the selected bus and deadline stay fixed. |

**A paragraph for subsection C**

> The expected arrival time of the selected bus is updated every 10 s. The waiting bus departs once the transfer is complete or the updated arrival time falls beyond the original deadline. In all cases, the wait ends no later than 60 s after the scheduled departure.

**Where should the feedback arrow go?**

<p align="center">
  <img src="assets/readme/bus-holding.svg" width="100%" alt="Select a connecting bus once. Depart if none qualifies. Otherwise wait 10 seconds, update its arrival estimate and decide whether to wait again. The feedback arrow returns to waiting, with the same bus and deadline.">
</p>

The arrow returns to **waiting**, not **selection**. A return to selection would allow the controller to switch buses. The [Methods guide](skills/mobility-manuscripts/references/methods.md) also covers learned models, constrained optimization and comparative test frameworks.

<details>
<summary><strong>Check your draft: 40 s have passed. The selected bus is now 25 s away. What happens?</strong></summary>

The controller ends the wait. Only 20 s remain. If the draft allows another 60 s, it has silently reset the deadline. If the diagram sends the controller back to the list of buses, it has changed the selection rule.

</details>

<a name="gallery"></a>

## 🎨 One question, three research figures

**Can a bus leave earlier without losing a transfer?** These editable examples extend the fictional notes above. For this gallery only, assume passengers can board as soon as the connecting bus arrives. The forecasts are illustrative, not outputs from a trained model. All times are measured from scheduled departure.

### 1. Research framework · What should the test compare?

Replay the same trip twice. Both rules end the wait at boarding or after 60 seconds, whichever comes first. Only the updated rule can also release the bus early when the predicted arrival passes the deadline.

![A transfer map, two possible arrivals and separate tests of the two holding rules. Both tests record waiting time and transfer success.](examples/figures/01-research-framework.svg)

[Editable SVG](examples/figures/01-research-framework.svg) · [Design a research framework](skills/mobility-manuscripts/references/figure.md#research-framework)

### 2. Model architecture · Where does the forecast come from?

This optional model illustrates one way to produce a forecast. Recent motion determines how much each remaining route segment contributes. The controller receives the prediction. The actual arrival is available only for training and evaluation.

![A motion encoder and a route encoder feed an attention operation. Their features predict arrival time, with a separate training path.](examples/figures/02-model-architecture.svg)

[Editable SVG](examples/figures/02-model-architecture.svg) · [Trace a model's information flow](skills/mobility-manuscripts/references/figure.md#model-architecture)

### 3. Case comparison · What did leaving early change?

Both forecasts put arrival at 70 seconds, so the updated rule releases the bus at 30 seconds. In A, the passengers arrive at 50 seconds and could have boarded under the fixed rule. In B, they arrive at 80 seconds and would miss either bus. **The same early departure costs a transfer in only one case.**

![Event-aligned scenes compare the two rules at the decision and at passenger arrival. Motion lines indicate departure and an empty stop means the bus has left.](examples/figures/03-case-comparison.svg)

[Editable SVG](examples/figures/03-case-comparison.svg) · [Choose a case and align the frames](skills/mobility-manuscripts/references/figure.md#qualitative-analysis)

<details>
<summary><strong>Try this on your own figure</strong></summary>

```text
$mobility-manuscripts
Read the research question and the passage that cites this figure.
What should a reader be able to see that the paragraph alone cannot show?
Propose a panel order, identify the essential arrows or comparisons,
and tell me what to remove. Give me a plan before drawing.
```

</details>

<a name="evidence"></a>

## 🔎 What can the results support?

A second fictional paper asks **when adaptive scheduling reduces delay**. The same comparison serves different purposes in the results and the conclusion.

<table>
  <tr>
    <th align="left" width="50%">📝 Draft</th>
    <th align="left" width="50%">✍️ Results</th>
  </tr>
  <tr>
    <td valign="top">As can be seen from the table, the adaptive scheduler demonstrates a performance improvement. At peak load the mean delays are 24 ms for fixed scheduling and 16 ms for adaptive scheduling. At light load the mean delays are 7 ms and 7 ms, respectively.</td>
    <td valign="top">Adaptive scheduling reduced mean delay at peak load from 24 to 16 ms. At light load, both schedulers averaged 7 ms.</td>
  </tr>
</table>

**Implication for test design:** A light-load test alone would miss the difference between the schedulers. Include peak load when comparing these two designs.

**What remains open:** Two tested loads cannot establish the load at which the advantage first appears. A threshold in the conclusion would need evidence beyond this table.

<a name="tasks"></a>

## 🧰 Bring the part you are working on

Open a task for a reusable request. Replace the section names with your own.

<details>
<summary><strong>My introduction asks one question, but the conclusion answers another.</strong></summary>

Supply the opening paragraphs, the main comparison and the conclusion.

```text
$mobility-manuscripts
Quote the research question and the sentence that comes closest to answering it.
Which part of the question is still open? Suggest the smallest correction
supported by the results. Discuss only. Do not change the files.
```

</details>

<details>
<summary><strong>My literature review reads like a list of papers.</strong></summary>

Supply the paragraph with its citation keys and the technical question it needs to resolve.

```text
$mobility-manuscripts
Revise only the second paragraph of Related Work. Group the papers by
the decision they help make. Explain what remains unresolved for this study.
Keep each citation beside its claim. Return the English paragraph only.
```

</details>

<details>
<summary><strong>My figure, equations and text disagree about a model update.</strong></summary>

Supply the diagram, the relevant equations and a description of what is executed.

```text
$mobility-manuscripts
Trace one update through the diagram and text. Which values are observations,
predictions and applied actions? List any contradictions with their locations.
If the sources disagree, ask what is correct before rewriting.
```

</details>

<details>
<summary><strong>I want to approve one paragraph at a time in LaTeX.</strong></summary>

Identify the comparison draft and the current source. Send the second request only after reviewing the first edit.

```text
$mobility-manuscripts
Unify the terminology in Methods, including whole phrases and symbols.
Mark changes in red against the original unmarked draft. Do not compile.
```

```text
The problem formulation is approved. Remove its review color only.
Keep the accepted wording and all other markings. Build the PDF.
```

</details>

The skill works from the material you supply. It does not run experiments, process datasets or audit records. The [editorial cases](tests/editorial-cases.md) include expected behavior and examples of what should remain unchanged.

<a name="install"></a>

## 📦 Install

Copy the entire [skills/mobility-manuscripts](skills/mobility-manuscripts) directory into your agent's skills directory. If using the standalone skill archive, extract its single `mobility-manuscripts` directory there. Keep `SKILL.md`, `agents/`, `references/`, and the license together.

For Codex, choose one location from the [local skills documentation](https://learn.chatgpt.com/docs/build-skills).

| Scope | Installed entry point |
|---|---|
| Personal | `~/.agents/skills/mobility-manuscripts/SKILL.md` |
| Project | `.agents/skills/mobility-manuscripts/SKILL.md` under the project root |

Start a new session and invoke `$mobility-manuscripts`. If it is missing, check for an extra directory level after extraction. The writing guides require no scripts, API keys, or external services. Building a manuscript requires the author's existing build tools.

## 📚 What is inside

The [entry point](skills/mobility-manuscripts/SKILL.md) distinguishes discussion, drafting, editing, and acceptance. It selects only the guides needed for the task.

| Writing task | Guides |
|---|---|
| 🧭 Frame a question and answer it consistently | [Introduction](skills/mobility-manuscripts/references/introduction.md) · [Title, abstract, conclusion](skills/mobility-manuscripts/references/framing.md) |
| 🔎 Synthesize prior work and explain the method | [Related work](skills/mobility-manuscripts/references/related-work.md) · [Methods and equations](skills/mobility-manuscripts/references/methods.md) |
| 🎨 Plan, draw or review a research figure | [Figure design](skills/mobility-manuscripts/references/figure.md) · [Method workflows](skills/mobility-manuscripts/references/figure.md#method-workflow) · [Editable examples](#gallery) |
| 📊 Present findings and place the evidence | [Results and discussion](skills/mobility-manuscripts/references/results.md) · [Figure captions](skills/mobility-manuscripts/references/figures-tables.md#figure-captions) · [Table titles, notes and layout](skills/mobility-manuscripts/references/figures-tables.md#table-captions-and-notes) |
| 🖋️ Preserve terminology and accepted revisions | [Language](skills/mobility-manuscripts/references/language.md) · [Revision workflow](skills/mobility-manuscripts/references/revision.md) |
| 🎙️ Explain a paper to a listener | [Technical explanations](skills/mobility-manuscripts/references/explanations.md) |

## 🤝 Contributing

Use fictional examples when proposing guidance. Include a short request, the expected edit, and something the editor should leave alone. The [editorial cases](tests/editorial-cases.md) illustrate this format.

The directory layout follows the [Agent Skills specification](https://agentskills.io/specification). The separation of instructions, topic guides, and examples draws on [K-Dense's scientific writing skill](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/scientific-writing/SKILL.md) and [Anthropic's Skill Creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md).

Released under the [MIT License](LICENSE).

<p align="right"><a href="#top">↑ Back to top</a></p>
