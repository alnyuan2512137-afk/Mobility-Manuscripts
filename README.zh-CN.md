<a name="top"></a>

<p align="center">
  <a href="README.md">English</a> &nbsp;·&nbsp; <strong>简体中文</strong>
</p>

<p align="center">
  <img src="assets/readme/cover-zh.svg" width="100%" alt="Mobility Manuscripts">
</p>

<p align="center"><strong>一个面向工程研究者的论文写作 skill。</strong></p>

<p align="center">
  <a href="#install"><img src="assets/readme/install-zh.svg" height="28" alt="安装"></a>&nbsp;
  <a href="skills/mobility-manuscripts/SKILL.md"><img src="assets/readme/skill-zh.svg" height="28" alt="技能入口"></a>&nbsp;
  <a href="tests/editorial-cases.md"><img src="assets/readme/examples-zh.svg" height="28" alt="试用案例"></a>&nbsp;
  <a href="LICENSE"><img src="assets/readme/license-zh.svg" height="28" alt="MIT 许可证"></a>
</p>

**Mobility Manuscripts 围绕研究问题组织整篇论文。** 从引言中提出的实际问题出发，说明为什么需要这项研究、提出的方法如何应对挑战，以及实验发现能为最初的决策提供什么依据。

示例来自交通、车辆和通信领域。写作规则可以直接用于其他工程论文。每篇新稿都从当前稿件建立术语表，沿用作者在该项目中确定的表达。可以用中文讨论，英文稿件默认仍用英文改写。

## 🧭 围绕研究问题形成论证闭环

<p align="center">
  <img src="assets/readme/research-question.svg" width="100%" alt="研究背景 → 研究空白 → 研究问题 → 挑战 → 提出框架 → 实验 → 研究发现 → 研究启示。研究发现回答研究问题，研究启示回应最初的实际需求。">
</p>

<p align="center"><a href="assets/readme/research-question.svg">SVG 矢量图</a> &nbsp;·&nbsp; <a href="assets/readme/research-question.pptx">可编辑 PowerPoint</a></p>

**研究发现回答研究问题。** 下文的调度示例关注“自适应调度在什么条件下能降低时延？”对比结果显示，高负载下时延降低，低负载下两种方法的时延相同。

**研究启示回到研究背景。** 如果工程师需要选择合适的测试条件来比较两种调度方法，那么只做低负载测试就会错过两者的差异。这时，高负载测试更有价值。

这八个环节贯穿全文，可以沿用原有的章节结构。只修改一段时，也可以用这条主线判断该段需要说明什么。

## ⚡ 快速试用

**检查全文逻辑。**

```text
$mobility-manuscripts
请沿着研究问题梳理全文。哪些发现回答了引言中的问题？
这些发现对开篇提出的实际决策有什么帮助？先指出衔接不上的地方，不修改正文。
```

**先讨论逻辑。**

```text
$mobility-manuscripts
先看引言前两段，告诉我哪些地方重复，研究问题为什么接得不自然。
用中文给出修改思路，先不改文件。
```

**按段修改。**

```text
$mobility-manuscripts
只改 Related Work 第二段。把解决同一个问题的方法放在一起讨论，
写清楚现有工作能做到什么，还有什么问题没解决。保留原引用，
给我修改后的完整英文段落，先不编译。
```

**统一术语并保留审阅痕迹。**

```text
$mobility-manuscripts
统一引言和方法中的术语，包括完整短语、缩写和符号。
与第一次标色前的稿件比较，修改处标红，其他章节不动。
用项目原有的方式编译 PDF。
```

## ✍️ 修改示例

<table>
  <tr>
    <th align="left" width="50%">📝 原文</th>
    <th align="left" width="50%">✨ 修改后</th>
  </tr>
  <tr>
    <td valign="top">As can be seen from the table, the adaptive scheduler demonstrates a performance improvement. At peak load the mean delays are 24 ms for fixed scheduling and 16 ms for adaptive scheduling. At light load the mean delays are 7 ms and 7 ms, respectively.</td>
    <td valign="top">Adaptive scheduling reduced mean delay at peak load from 24 to 16 ms. At light load, both schedulers averaged 7 ms.</td>
  </tr>
</table>

修改后先说明哪种条件下两种方法有差别，再用一个对照说明差别在哪种条件下消失。示例为虚构内容。

实际写作以作者提供的材料为准。实验部分只涉及设置、结果和讨论的写法，不承担实验执行、数据处理或核查。

<a name="install"></a>

## 📦 安装

从仓库中复制整个 [skills/mobility-manuscripts](skills/mobility-manuscripts) 文件夹。如果使用独立安装包，解压后直接使用其中的 `mobility-manuscripts` 文件夹，保留内部目录结构。

根据 [Codex 本地技能说明](https://learn.chatgpt.com/docs/build-skills)，选择一个安装位置。

| 使用范围 | 安装后的入口文件 |
|---|---|
| 个人使用，跨项目调用 | `~/.agents/skills/mobility-manuscripts/SKILL.md` |
| 仅在一个项目中使用 | 项目根目录下的 `.agents/skills/mobility-manuscripts/SKILL.md` |

在新会话中用 `$mobility-manuscripts` 调用。若未显示，检查解压时是否多套了一层同名文件夹。写作指南本身无需额外脚本、密钥或外部服务。编译论文沿用当前项目的工具。

## 📚 写作指南

[主文件](skills/mobility-manuscripts/SKILL.md)先区分讨论、起草、修改和确认，再按需读取对应指南。

| 想解决的问题 | 具体指南 |
|---|---|
| 🧭 如何从实际需求引出研究问题，让结论回应问题 | [引言](skills/mobility-manuscripts/references/introduction.md) · [题目、摘要与结论](skills/mobility-manuscripts/references/framing.md) |
| 🔎 如何从已有工作讲到方法选择，再讲清原理 | [相关工作与引用](skills/mobility-manuscripts/references/related-work.md) · [方法与公式](skills/mobility-manuscripts/references/methods.md) |
| 📊 如何组织主要发现，分配正文、图和表的作用 | [实验结果与讨论](skills/mobility-manuscripts/references/results.md) · [图表与排版](skills/mobility-manuscripts/references/figures-tables.md) |
| 🖋️ 如何保持前后表达一致，按指定版本标注或恢复 | [语言与术语](skills/mobility-manuscripts/references/language.md) · [修改与审阅](skills/mobility-manuscripts/references/revision.md) |
| 🎙️ 如何解释一个公式、模块或整篇研究 | [技术解释与口头汇报](skills/mobility-manuscripts/references/explanations.md) |

## 🤝 参与改进

欢迎用虚构例子说明写作问题，附上修改要求、预期效果和应保持不变的内容。可以参考[试用案例](tests/editorial-cases.md)。

目录结构遵循 [Agent Skills 规范](https://agentskills.io/specification)。按需读取指南和示例测试的组织方式参考了 [K-Dense 的科学写作技能](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/scientific-writing/SKILL.md) 和 [Anthropic 的 Skill Creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md)。运行时无需安装这些项目。

本项目采用 [MIT 许可证](LICENSE)。

<p align="right"><a href="#top">↑ 返回顶部</a></p>
