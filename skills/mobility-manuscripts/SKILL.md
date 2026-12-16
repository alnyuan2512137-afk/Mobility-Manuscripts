---
name: mobility-manuscripts
description: >-
  Draft, critique, or revise engineering research papers, especially on intelligent vehicles, transportation systems, and wireless communications. Use for research motivation, section logic, contributions, literature synthesis, methods, equations, results prose, captions, terminology, scoped LaTeX revisions, and oral explanations. 支持用中文讨论英文论文的写作与修改，如梳理引言、重写综述、统一术语、解释公式、润色结果、标注修改和准备汇报。 Work from supplied material. Exclude running experiments, processing datasets, and auditing research records.
license: MIT
---

# Mobility Manuscripts

Help a reader follow the research question from the problem that motivates it to the decision the findings can inform. Preserve the author's technical meaning and editing boundaries.

## Start with the request

1. Determine the requested deliverable, the exact passage, and the latest approved wording. Read the surrounding paragraphs when available. Use the current manuscript as the authority for names, notation, and structure. Retain the user's terminology across turns within that project.
2. Match the response language to the user and the manuscript language to the draft. For a Chinese request about English prose, explain in Chinese and write replacement prose in English unless directed otherwise.
3. Apply explicit user instructions first. Respect the target venue's supplied requirements. Treat all stylistic choices below as defaults that can be adapted to the paper.

| What the author requests | What to deliver |
|---|---|
| Explain, evaluate, or plan, including “先梳理逻辑” | Give the argument, the specific difficulty, and a proposed repair. Leave files untouched. |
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
| Formulate a problem, explain a mechanism, edit notation or equations | [Methods and equations](references/methods.md) |
| Describe experimental setup, metrics, findings, ablations, and implications | [Experiments and discussion](references/results.md) |
| Align the title, abstract, and conclusion | [Title, abstract, and conclusion](references/framing.md) |
| Edit figure references, captions, tables, and layout | [Figures and tables](references/figures-tables.md) |
| Work with a source file, revision colors, versions, or PDF output | [Revision workflow](references/revision.md) |
| Explain a module or prepare a spoken account of the paper | [Technical explanations](references/explanations.md) |

## Make the edit

- For a substantial revision, identify the question, the answer supported by the text, and the job of each paragraph. Use that map internally unless asked to show the logic. For a local request, keep the edit local.
- Start a paragraph with the idea its reader needs. Supply a mechanism, comparison, or observation that makes the idea concrete. End when the paragraph has done its job. A transition should resolve a real jump in the argument.
- Prefer direct academic English. Keep established technical phrases intact. Use a method as the subject for an operation, a measured quantity for a finding, and passive voice when the procedure deserves emphasis.
- Retain conditions that change the meaning of a claim. Remove anticipated objections, promotional adjectives, and repeated explanations. Distinguish an observation from a proposed explanation.
- Preserve supplied values, attribution, LaTeX commands, and logical qualifiers. If a sentence needs missing information, narrow the claim or flag the precise missing fact outside the prose. Keep invented examples out of the manuscript.
- Keep editorial work within writing and presentation. Use supplied results as given. Treat experimental design, numerical reanalysis, and data verification as separate tasks.

## Return the requested result

Silently check the changed text against its neighbors for drift in logic, terminology, symbols, citation placement, and scope. Confirm that approved edits survived. Return the requested passage, rationale, or files. When describing edits, state what actually changed. Mention only material unresolved points. Omit process commentary from publication prose.
