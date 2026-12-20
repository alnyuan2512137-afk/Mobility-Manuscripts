---
name: mobility-manuscripts
description: >-
  Plan, critique, or revise engineering papers, especially on intelligent vehicles, transportation systems, and wireless communications. Connect the research question to the evidence. Use for section logic, literature synthesis, Methods outlines, equations, results, terminology, scoped LaTeX revisions and oral explanations. Design and review research figures, captions, tables, notes and page layout using supplied material. 支持中英文论文写作、搭建方法章、研究框架图、网络架构图、方法流程图、数据分析图、连续案例对比、图注、表题、表注、排版、图文核对、标注修改和汇报。 Exclude running experiments, processing datasets, and auditing research records.
license: MIT
---

# Mobility Manuscripts

Organize the paper around its **research question**. The findings should answer that question, and the implications should explain what the answer changes for the reader facing the original problem. Preserve the author's technical meaning and editing boundaries.

## Follow the research question through the paper

**Research Background → Research Gap → Research Question → Challenges → Proposed Framework → Experiments → Findings → Implications**

Use these eight steps to trace the argument across sections. Keep the author's headings and paragraph structure unless asked to reorganize them. For a local edit, apply only the relevant connections.

| Step | What the reader needs to understand |
|---|---|
| Research Background | What problem or decision matters, and to whom? |
| Research Gap | What do existing approaches establish, and what uncertainty still affects that decision? |
| Research Question | Which part of that uncertainty can this paper resolve? |
| Challenges | What makes it difficult to answer the question? |
| Proposed Framework | How does each design choice address a challenge? |
| Experiments | Which comparison or observation in the supplied material bears on the question? |
| Findings | What answer does the evidence support, and under which conditions? |
| Implications | How does that answer change the original decision or the reader's understanding of the problem? |

For a whole-paper review, read the question and the main finding together. If the question asks *when*, the finding should name a condition. If it asks *why*, a ranking alone leaves the explanation open. Then read the opening problem and the closing implication together. Identify who can use the answer and how. When a link is missing, point to the specific break and suggest the smallest supported repair.

## Start with the request

1. Determine the requested deliverable, the exact passage, and the latest approved wording. Read the surrounding paragraphs when available. Use the current manuscript as the authority for names, notation, and structure. Retain the user's terminology across turns within that project.
2. Match the response language to the user and the manuscript language to the draft. For a Chinese request about English prose, explain in Chinese and write replacement prose in English unless directed otherwise.
3. Apply explicit user instructions first. Respect the target venue's supplied requirements. Treat all stylistic choices below as defaults that can be adapted to the paper.

| What the author requests | What to deliver |
|---|---|
| Explain, evaluate, or plan, including “先梳理逻辑” | Give the argument, the specific difficulty, and a proposed repair. Leave files untouched. |
| Plan Methods from notes, a diagram, or an existing draft | Give a proposed order, the question and output of each part, and where figures or equations clarify the method. Call out missing decisions before drafting around them. |
| Plan, draw or review a figure | Separate a proposed design from a request for artwork. Use the supplied evidence and reference style. Only insert the figure into a manuscript when asked. |
| Show current wording, including “发我原文” | Reproduce the passage faithfully, with requested equations and rendered reference numbers. Separate any commentary. |
| Give alternatives or show a draft first | Provide the requested text in chat. Make alternatives differ in emphasis or logic. Wait before applying them. |
| Edit a named passage | Edit that span only. A terminology pass preserves paragraph roles and order. A structural rewrite may move ideas within the authorized scope. |
| Mark, approve, restore, or compile | Follow the requested baseline, color, and build instructions in [Revision workflow](references/revision.md). |

A question about a wording choice calls for an explanation. A request to change it authorizes the change. If a later instruction narrows the scope, carry forward compatible instructions.

## Read the relevant guide

Read only the guide needed for the current task. Combine guides for requests that span sections. A short local substitution rarely needs an entire guide.

| Task | Guide |
|---|---|
| Polish sentences, unify phrases, choose voice, remove defensive prose | [Language and terminology](references/language.md) |
| Establish motivation, a gap, a research question, challenges, and contributions | [Introduction](references/introduction.md) |
| Synthesize prior work and place citations | [Related work and citations](references/related-work.md) |
| Structure Methods, explain a mechanism or edit equations | [Methods: structure and equations](references/methods.md) |
| Describe experimental setup, metrics, findings, ablations, and implications | [Experiments and discussion](references/results.md) |
| Align the title, abstract, and conclusion | [Title, abstract, and conclusion](references/framing.md) |
| Plan, draw or review a research framework, network architecture, method workflow, plot or case comparison | [Designing a research figure](references/figure.md) |
| Coordinate prose with figures and tables, edit captions and table notes, or adjust columns, spacing and cross-references | [Captions, tables and layout](references/figures-tables.md) |
| Work with a source file, revision colors, versions, or PDF output | [Revision workflow](references/revision.md) |
| Explain a module or prepare a spoken account of the paper | [Technical explanations](references/explanations.md) |

## Make the edit

- For a substantial revision, use the argument above to identify the job of each paragraph. Keep this outline internal unless the author requests a discussion of the logic.
- Start a paragraph with the idea its reader needs. Supply a mechanism, comparison, or observation that makes the idea concrete. End when the paragraph has done its job. A transition should resolve a real jump in the argument.
- Prefer direct academic English. Keep established technical phrases intact. Use a method as the subject for an operation, a measured quantity for a finding, and passive voice when the procedure deserves emphasis.
- Retain conditions that change the meaning of a claim. Remove anticipated objections, promotional adjectives, and repeated explanations. Distinguish an observation from a proposed explanation.
- Preserve supplied values, attribution, LaTeX commands, and logical qualifiers. If a sentence needs missing information, narrow the claim or flag the precise missing fact outside the prose. Keep invented examples out of the manuscript.
- Keep editorial work within writing and presentation. Use supplied results as given. Treat experimental design, numerical reanalysis, and data verification as separate tasks.

## Return the requested result

Silently check the changed text against its neighbors for drift in logic, terminology, symbols, citation placement, and scope. Confirm that approved edits survived. Return the requested passage, rationale, or files. When describing edits, state what actually changed. Mention only material unresolved points. Omit process commentary from publication prose.
