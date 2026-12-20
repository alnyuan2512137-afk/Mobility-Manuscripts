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

**Mobility Manuscripts 帮你从零散的技术笔记出发，围绕研究问题写一篇工程论文。** 手里只有一张框架图、不知道方法章怎么分节，或者拿不准一张表能支撑多大的结论，都可以先让它解释问题出在哪里，再决定改不改稿。

示例来自交通、车辆和通信领域。可以用中文讨论英文稿件。每篇新稿都从当前材料中确定术语，默认保留原稿语言。

[直接试一个完整案例](#walkthrough) · [论文配图示例](#gallery) · [看数据能支持什么结论](#evidence) · [按任务选用法](#tasks) · [安装](#install)

## 🧭 围绕研究问题形成论证闭环

<p align="center">
  <img src="assets/readme/research-question.svg" width="100%" alt="研究背景 → 研究空白 → 研究问题 → 挑战 → 提出框架 → 实验 → 研究发现 → 研究启示。研究发现回答研究问题，研究启示回应最初的实际需求。">
</p>

<p align="center"><a href="assets/readme/research-question.svg">SVG 矢量图</a> &nbsp;·&nbsp; <a href="assets/readme/research-question.pptx">可编辑 PowerPoint</a></p>

研究问题决定了什么才算回答。如果问“什么条件下有效”，只报一个平均分还缺少条件。如果问“为什么有效”，只给出排名也解释不了原因。八个环节用于检查整篇论文的论证，不要求把论文拆成八节。

<a name="walkthrough"></a>

## ⚡ 从几行笔记到方法章

**“控制器每 10 秒更新一次。”** 究竟是重新选一辆要等的车，还是判断要不要继续等原来那辆车？这一点没写清楚，读者按图复现时就可能实现另一套方法。

安装后，把下面的虚构案例直接复制到新会话即可，不需要准备论文或数据集。

```text
$mobility-manuscripts
一辆公交车到计划发车时间后，最多可以等候换乘乘客 60 秒。
只考虑预计在这 60 秒内到站的接驳车，没有符合条件的车就发车。
选择换乘人数最多的一辆接驳车，选定后不再更换。
每 10 秒更新它的预计到站时间。换乘完成、预计到站时间超过原定
截止时刻，或等待时间用尽，满足任一条件就发车。
请用中文规划方法章，写出反馈部分的英文正文，再给出流程图。
不要自行补充预测模型，也不要修改文件。
```

### 一种可行的分节方式

| 小节 | 这节要让读者明白什么 |
|---|---|
| **A. Problem Formulation** | 到计划发车时刻，已知哪些信息？60 秒限制的是总等待时间。 |
| **B. Connection Selection** | 哪些接驳车符合条件，怎么选，没车可选时怎么办？交给下一节的是一辆确定的接驳车。 |
| **C. Holding and Departure** | 每 10 秒重新判断什么？是否继续等可以改变，选中的车和截止时刻保持不变。 |

**由此写出的 C 节正文**

> The expected arrival time of the selected bus is updated every 10 s. The waiting bus departs once the transfer is complete or the updated arrival time falls beyond the original deadline. In all cases, the wait ends no later than 60 s after the scheduled departure.

**反馈箭头应该指向哪里？**

<p align="center">
  <img src="assets/readme/bus-holding-zh.svg" width="100%" alt="只选一次接驳车。没有符合条件的车就发车，否则每等候 10 秒便更新预计到站时间，判断是否继续等候。反馈箭头指向等待环节，接驳车和截止时刻不变。">
</p>

箭头回到**继续等待**。如果回到**选择接驳车**，图里就允许中途换车了。[方法章指南](skills/mobility-manuscripts/references/methods.md)还分别讲了学习模型、约束优化和对比测试框架怎么组织。

<details>
<summary><strong>用一个具体时刻检查：已经等了 40 秒，接驳车还要 25 秒才到，这时怎么办？</strong></summary>

应该发车。原定等待时间只剩 20 秒。如果读完正文还能再等 60 秒，说明截止时刻被悄悄重置了。如果沿着图中的箭头又要重新选车，说明图改变了选择规则。

</details>

<a name="gallery"></a>

## 🎨 同一个研究问题，三张图分别讲什么？

**能否让公交车早点发车，又不让乘客错过换乘？** 以下三张可编辑的示例图延续上面的虚构案例，假设接驳车到站后乘客即可换乘。图中时刻均从计划发车时刻算起，预测值仅用于演示，并非实际训练结果。

### 1. 研究框架图｜怎样设计对照，才能回答研究问题？

同一趟行程分别按两种规则回放。两种规则都在换乘完成或等待满 60 秒时发车。区别在于，采用更新规则时，如果预计到站时刻超过截止时刻，公交车还可以提前发车。

![从换乘线路、两种实际到站情况，到两条独立的测试路径。两种规则都记录等待时长和换乘结果。](examples/figures/01-research-framework.svg)

[可编辑 SVG](examples/figures/01-research-framework.svg) · [研究框架图的组织方式](skills/mobility-manuscripts/references/figure.md#research-framework)

### 2. 模型架构图｜预计到站时刻是怎么得到的？

这里另设一个示例模型，展示一种可能的预测方式。车辆近期的运动状态决定了剩余各路段在预测中的权重。控制器接收的是预测值，实际到站时刻只用于训练和评估。

![车辆运动和剩余路线分别编码，通过注意力加权得到路线特征。图中分开标出到站时刻预测、发车决策和训练路径。](examples/figures/02-model-architecture.svg)

[可编辑 SVG](examples/figures/02-model-architecture.svg) · [如何画清模型的信息流](skills/mobility-manuscripts/references/figure.md#model-architecture)

### 3. 案例对比图｜同样提前发车，乘客都会错过换乘吗？

第 30 秒，两趟接驳车都预计在第 70 秒到站，采用更新规则的公交车因此提前发车。A 中乘客实际在第 50 秒到站，按原规则还能赶上。B 中乘客直到第 80 秒才到，两种规则下都赶不上。**同一个发车决定，只在 A 中改变了换乘结果。**

![按发车决策和乘客到站两个事件对齐画面。车后的运动线表示正在发车，空站台表示车辆已经离开。](examples/figures/03-case-comparison.svg)

[可编辑 SVG](examples/figures/03-case-comparison.svg) · [如何选择案例、对齐关键帧](skills/mobility-manuscripts/references/figure.md#qualitative-analysis)

<details>
<summary><strong>用自己的论文试一次</strong></summary>

```text
$mobility-manuscripts
阅读研究问题和引用这张图的正文。有哪些信息只看正文很难理解，需要图来展示？
请给出分区和阅读顺序，指出必须保留的箭头或对照关系，以及可以删掉的内容。
先讲方案，暂时不绘图。
```

</details>

<a name="evidence"></a>

## 🔎 一张表能支持多大的结论？

另一个虚构例子问的是：**自适应调度在什么条件下能降低时延？** 同样两组数据，写结果和写结论时承担的任务不同。

<table>
  <tr>
    <th align="left" width="50%">📝 原文</th>
    <th align="left" width="50%">✍️ 结果段</th>
  </tr>
  <tr>
    <td valign="top">As can be seen from the table, the adaptive scheduler demonstrates a performance improvement. At peak load the mean delays are 24 ms for fixed scheduling and 16 ms for adaptive scheduling. At light load the mean delays are 7 ms and 7 ms, respectively.</td>
    <td valign="top">Adaptive scheduling reduced mean delay at peak load from 24 to 16 ms. At light load, both schedulers averaged 7 ms.</td>
  </tr>
</table>

**对测试设计的启示：** 如果只在低负载下测试，就会错过两种调度方法的差别。要区分这两种方法，应把高负载纳入测试。

**还不能回答的问题：** 只测了两个负载水平，无法确定优势从哪个负载开始出现。如果结论给出了具体阈值，就超出了这张表能支持的范围。

<a name="tasks"></a>

## 🧰 按改稿需求选择用法

展开与你当前稿件最接近的一项，把示例中的章节名替换成自己的即可。

<details>
<summary><strong>引言提了一个问题，结论却在回答另一个问题。</strong></summary>

提供引言开头、主要对比结果和结论。

```text
$mobility-manuscripts
摘出研究问题，再找出结论里最接近回答它的原句。
哪一部分还没有回答？现有结果最多支持怎样的修改？
先讨论，给出最小修改建议，不要改文件。
```

</details>

<details>
<summary><strong>Related Work 写成了逐篇介绍文献。</strong></summary>

提供原段落、引用键和这段要说明的技术问题。

```text
$mobility-manuscripts
只改 Related Work 第二段。按已有工作解决了什么问题来组织文献，
写清楚当前研究还需要解决什么。保留每条引用与论述的对应关系，
只给我修改后的完整英文段落。
```

</details>

<details>
<summary><strong>模型图、公式和正文对同一次更新的描述不一致。</strong></summary>

提供结构图、对应公式和执行过程的说明。

```text
$mobility-manuscripts
沿着图和正文走一遍更新过程，区分观测值、预测值和实际执行的动作。
列出不一致的地方和具体位置。如果原始材料有冲突，先问我，不要直接改写。
```

</details>

<details>
<summary><strong>LaTeX 稿件要分段审阅，已经确认的内容不能改回去。</strong></summary>

指定比对基准和当前源文件。先发第一条指令，审阅后再发第二条。

```text
$mobility-manuscripts
统一方法章中的用词，包括完整短语和符号。
与第一次标色前的原稿比较，修改处标红，先不编译。
```

```text
问题描述这一节已经确认，只把这一节的标色恢复正常。
保留已接受的文字，其他地方继续标红，重新编译 PDF。
```

</details>

实际写作以作者提供的材料为准。Skill 不代跑实验、不处理数据集，也不核查实验记录。[试用案例](tests/editorial-cases.md)列出了不同请求的预期表现和不应改动的内容。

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
| 🔎 如何从已有工作讲到方法选择，再讲清原理 | [相关工作与引用](skills/mobility-manuscripts/references/related-work.md) · [方法章结构与公式](skills/mobility-manuscripts/references/methods.md) |
| 🎨 如何选图、绘制框架与模型、组织案例对比 | [论文配图指南](skills/mobility-manuscripts/references/figure.md) · [方法流程图](skills/mobility-manuscripts/references/figure.md#method-workflow) · [可编辑示例](#gallery) |
| 📊 如何组织主要发现，安排图注和表格 | [实验结果与讨论](skills/mobility-manuscripts/references/results.md) · [图注写法](skills/mobility-manuscripts/references/figures-tables.md#figure-captions) · [表题、表注与排版](skills/mobility-manuscripts/references/figures-tables.md#table-captions-and-notes) |
| 🖋️ 如何保持前后表达一致，按指定版本标注或恢复 | [语言与术语](skills/mobility-manuscripts/references/language.md) · [修改与审阅](skills/mobility-manuscripts/references/revision.md) |
| 🎙️ 如何解释一个公式、模块或整篇研究 | [技术解释与口头汇报](skills/mobility-manuscripts/references/explanations.md) |

## 🤝 参与改进

欢迎用虚构例子说明写作问题，附上修改要求、预期效果和应保持不变的内容。可以参考[试用案例](tests/editorial-cases.md)。

目录结构遵循 [Agent Skills 规范](https://agentskills.io/specification)。按需读取指南和示例测试的组织方式参考了 [K-Dense 的科学写作技能](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/scientific-writing/SKILL.md) 和 [Anthropic 的 Skill Creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md)。运行时无需安装这些项目。

本项目采用 [MIT 许可证](LICENSE)。

<p align="right"><a href="#top">↑ 返回顶部</a></p>
