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

**Mobility Manuscripts organizes an engineering paper around its research question.** It helps authors explain why the question matters, connect the proposed framework to the experiments, and show how the findings inform the decision that motivated the study.

The examples draw on transportation, vehicles, and communications. The writing guidance also works for papers in other engineering fields. Give instructions in Chinese or English. The skill keeps the manuscript in its original language unless you request a change.

## 🧭 How the research question shapes the paper

<p align="center">
  <img src="assets/readme/research-question.svg" width="100%" alt="Research Background → Research Gap → Research Question → Challenges → Proposed Framework → Experiments → Findings → Implications. The findings answer the research question. The implications inform the original decision.">
</p>

<p align="center"><a href="assets/readme/research-question.svg">SVG</a> &nbsp;·&nbsp; <a href="assets/readme/research-question.pptx">Editable PowerPoint</a></p>

**Findings answer the research question.** In the scheduling example below, the question is when adaptive scheduling reduces delay. The comparison shows an improvement at peak load and no change at light load.

**Implications return to the original problem.** If an engineer needs to choose a load for comparing the two schedulers, the peak-load test reveals the difference that the light-load test misses.

The eight steps describe the argument across the paper. You can keep your existing headings and use the same approach to revise a single paragraph.

## ⚡ Try it

```text
$mobility-manuscripts
Trace the research question through this draft. Which findings answer it?
What do they change for the reader facing the original problem?
Point out any missing links before revising the text.
```

```text
$mobility-manuscripts
Read the first two paragraphs of the introduction. Where does the argument
repeat itself? Explain the missing link to the research question and suggest
a structure. Leave the manuscript unchanged.
```

```text
$mobility-manuscripts
只修改相关工作的第二段。按已有方法解决了什么、还有哪个问题没解决来组织。
保留引用和术语，给我修改后的英文全文，不用编译。
```

## ✍️ What an edit looks like

<table>
  <tr>
    <th align="left" width="50%">📝 Draft</th>
    <th align="left" width="50%">✨ Revision</th>
  </tr>
  <tr>
    <td valign="top">As can be seen from the table, the adaptive scheduler demonstrates a performance improvement. At peak load the mean delays are 24 ms for fixed scheduling and 16 ms for adaptive scheduling. At light load the mean delays are 7 ms and 7 ms, respectively.</td>
    <td valign="top">Adaptive scheduling reduced mean delay at peak load from 24 to 16 ms. At light load, both schedulers averaged 7 ms.</td>
  </tr>
</table>

The revision leads with the condition under which the choice matters. The example is fictional.

The skill works from the findings you supply. Its scope covers writing, interpretation of the supplied prose, and presentation. Experiment execution and data auditing are outside its scope.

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
| 📊 Present findings and their implications | [Results and discussion](skills/mobility-manuscripts/references/results.md) · [Figures and tables](skills/mobility-manuscripts/references/figures-tables.md) |
| 🖋️ Preserve terminology and accepted revisions | [Language](skills/mobility-manuscripts/references/language.md) · [Revision workflow](skills/mobility-manuscripts/references/revision.md) |
| 🎙️ Explain a paper to a listener | [Technical explanations](skills/mobility-manuscripts/references/explanations.md) |

## 🤝 Contributing

Use fictional examples when proposing guidance. Include a short request, the expected edit, and something the editor should leave alone. The [editorial cases](tests/editorial-cases.md) illustrate this format.

The directory layout follows the [Agent Skills specification](https://agentskills.io/specification). The separation of instructions, topic guides, and examples draws on [K-Dense's scientific writing skill](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/scientific-writing/SKILL.md) and [Anthropic's Skill Creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md).

Released under the [MIT License](LICENSE).

<p align="right"><a href="#top">↑ Back to top</a></p>
