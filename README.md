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

[Try a worked example](#walkthrough) · [See an evidence check](#evidence) · [Choose an editing task](#tasks) · [Install](#install)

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

```mermaid
flowchart LR
    pick["Select once"] -->|None eligible| leave([Depart])
    pick -->|Bus selected| wait["Wait 10 s"]
    wait --> update["Update arrival estimate"]
    update --> check{"Keep waiting?"}
    check -->|Yes| wait
    check -->|No| leave
    classDef default fill:#EEF2F9,stroke:#6979AC,color:#243957
    style check fill:#FCF1DC,stroke:#A17824,color:#674906
    style leave fill:#E4F3EE,stroke:#518578,color:#214E46
```

The arrow returns to **waiting**, not **selection**. A return to selection would allow the controller to switch buses. The [Methods guide](skills/mobility-manuscripts/references/methods.md) also covers learned models, constrained optimization and comparative test frameworks.

<details>
<summary><strong>Check your draft: 40 s have passed. The selected bus is now 25 s away. What happens?</strong></summary>

The controller ends the wait. Only 20 s remain. If the draft allows another 60 s, it has silently reset the deadline. If the diagram sends the controller back to the list of buses, it has changed the selection rule.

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
| 🔎 Synthesize prior work and explain the method | [Related work](skills/mobility-manuscripts/references/related-work.md) · [Methods, diagrams and equations](skills/mobility-manuscripts/references/methods.md) |
| 📊 Present findings and their implications | [Results and discussion](skills/mobility-manuscripts/references/results.md) · [Figures and tables](skills/mobility-manuscripts/references/figures-tables.md) |
| 🖋️ Preserve terminology and accepted revisions | [Language](skills/mobility-manuscripts/references/language.md) · [Revision workflow](skills/mobility-manuscripts/references/revision.md) |
| 🎙️ Explain a paper to a listener | [Technical explanations](skills/mobility-manuscripts/references/explanations.md) |

## 🤝 Contributing

Use fictional examples when proposing guidance. Include a short request, the expected edit, and something the editor should leave alone. The [editorial cases](tests/editorial-cases.md) illustrate this format.

The directory layout follows the [Agent Skills specification](https://agentskills.io/specification). The separation of instructions, topic guides, and examples draws on [K-Dense's scientific writing skill](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/scientific-writing/SKILL.md) and [Anthropic's Skill Creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md).

Released under the [MIT License](LICENSE).

<p align="right"><a href="#top">↑ Back to top</a></p>
