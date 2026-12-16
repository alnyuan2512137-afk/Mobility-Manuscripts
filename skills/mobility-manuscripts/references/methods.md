# Methods and equations

## Explain the idea before the machinery

Use one or two sentences to state what the section formulates and how the main components are connected. Use “This section” when describing the organization of the text. Refer to a diagram after establishing what it depicts. Avoid starting a subsection with a figure number or a list of module names.

In the problem formulation, define the available information, the decision or prediction, and the desired outcome. Include constraints only when they help define the task. Move the search procedure, model architecture, and training settings to their own passages. A reader should understand the problem before encountering the proposed solution.

For each major design choice, identify the challenge it addresses and explain how it helps answer the research question. Then describe what each component receives, what it does, and how its output is used. A short component may need only two sentences. Separate operations performed during training from those performed at inference. Distinguish what is predicted from what is actually applied.

## Write equations that clarify the mechanism

1. State the purpose of the expression in words. Use a displayed equation for a central transformation, objective, or otherwise ambiguous definition. Keep simple definitions inline when they fit easily.
2. Introduce quantities in the order the reader needs them. Define the meaning, role, index range, and unit when relevant. Use the manuscript's existing symbols. Distinguish a time step, an elapsed duration, a prediction horizon, and an iteration number.
3. Treat a display as part of its sentence. Follow a comma with “where” and definitions of new symbols. Avoid a second recital of symbols already defined. Explain how a term affects a decision if its name alone leaves that unclear.
4. Preserve operators, signs, normalization, mathematical conditions, and equation labels during wording edits. When a formula revision is requested, keep the same mathematical meaning unless the user explicitly changes it. Do not invent an equation for a mechanism the source leaves unspecified.
5. Match notation for scalars, vectors, sets, subscripts, and operators throughout the paper. Use descriptive upright subscripts for labels where consistent with the manuscript. Check for symbol collisions before renaming.

**Illustrative LaTeX**

```tex
The scheduler selects the route with the lowest predicted delivery cost,
\begin{equation}
  r^\star = \arg\min_{r\in\mathcal{R}} \bigl(d_r+\lambda e_r\bigr),
  \label{eq:route}
\end{equation}
where \(\mathcal{R}\) is the set of available routes, \(d_r\) is the
predicted delay, and \(e_r\) is the energy required to transmit a packet.
The weight \(\lambda\) converts energy into delay units.
```

This is sufficient if the reader needs to understand the choice. Add a term's calculation only when the task requires it or the choice would otherwise be ambiguous. If two terms appear redundant, distinguish what each measures before proposing a shorter presentation.

## Keep detail in the right place

- Give the operational meaning of a concept before mentioning an implementation. “The controller updates the command after each measurement” is clearer than a description of a software callback.
- Place settings essential to the definition of a method next to the method. Collect routine configuration in the designated setup section when needed for the paper. Avoid internal project labels, file paths, script names, or checkpoint names.
- In a two-column layout, choose a short equivalent expression or align a long display at a meaningful operator. Keep the equation number clear. Avoid shrinking the entire equation to make it fit. Preserve the existing reference style, such as `\eqref{eq:route}`.
