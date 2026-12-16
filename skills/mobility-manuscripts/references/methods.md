# Writing the Methods section

Use this guide to plan a chapter, draft a subsection, or repair a missing explanation. For an equation-only edit, go straight to [Equations and notation](#equations-and-notation). Keep approved headings unless the author asks for a new structure.

## Build the chapter from the research question

Start with the comparison or decision the paper needs to make possible. Work backward from the experiment: what must the method produce, what information is available when it produces it, and what must stay the same across conditions? Then write forward, in the order a reader needs those answers.

For a planning request, offer a compact outline. Give each subsection a **reader question**, the **operation or definition** that answers it, and the **output** used next. Add a figure or equation only where it resolves a specific difficulty. Identify any missing fact that would change the outline. For a prose request, use this reasoning privately.

Choose a structure that fits the contribution:

- **Learned model:** task and representation → encoding and fusion → prediction or generation → training and inference. Explain an interaction where it changes a representation, even if its training loss appears later.
- **Decision and control:** available options → selection → optimization of the selected option → execution and feedback. Separate selection from optimization when they decide different things or run at different times.
- **Evaluation framework:** test question and unit of comparison → construction of test conditions → interfaces and execution → observations used for comparison. State what is shared, what differs, and what may evolve independently. Leave dataset counts and measured outcomes to Experiments.

Combine these patterns when the paper does. A new subsection is useful when the **question changes**. A change of software component alone rarely warrants one. Give parallel branches a common starting point and say where they meet. A baseline that bypasses a stage should remain visible in the prose and figure.

### Worked outline: a controller that uses a learned predictor

The following fictional paper asks when adapting transmit power helps deliver a packet before a deadline. A relay and channel are selected once per packet. Power can change between transmission attempts.

| Subsection | Question to answer | What the next part receives |
|---|---|---|
| A. Problem formulation | What is observed, what can be chosen, and what counts as timely delivery? | A packet deadline, available links and admissible decisions. |
| B. Link prediction | What can be estimated before a transmission? | Predicted delay and energy for each relay–channel pair at a reference power. |
| C. Relay and channel selection | Which combinations are feasible, and how are they compared? | One pair for the packet, not two independent rankings. |
| D. Power allocation | With that pair fixed, which power is used for the next attempt? | A feasible transmit power for that attempt. |
| E. Feedback and termination | What happens after success, failure, or expiry? | A delivery outcome or updated information for another attempt. |

Compare the outline with the intended evidence. If the predictor is shared by both controllers, explain it once. If only power adaptation differs, the reader needs to see exactly where that distinction enters. The task does not call for a claim that the predictor itself improves delivery.

## Write the parts in order

Give each substantive subsection a clear opening: name the decision or missing information left by the previous step. Explain the operation that resolves it. End with what is now available to the next step, if that connection is not already obvious. For a simple operation this may take only two sentences. Reserve a separate paragraph for a mechanism a reader could otherwise implement in two different ways.

### Lead-in and problem formulation

Use one or two sentences to tell the reader how the method makes the study possible. Use “This section” for the role of the text. Introduce the operation before referring to its figure. If the introduction already gives the framework, skip a second overview.

> This section formulates the packet delivery problem and describes how a relay and a channel are selected for each packet. It then explains how transmission feedback is used to adjust power on the selected link.

Define the system boundary and the information available **at decision time**. Introduce the actors, time index and shared inputs once. For each distinct task, state the required output and the criterion or constraint that defines success. A distribution to learn, a choice to make and an outcome to compare can share notation without sharing an objective.

Check whether another method could solve the problem as stated. If the definition already requires the proposed encoder or solver, move that detail to the relevant subsection. Keep future observations used as training targets separate from inputs available at inference.

For example, “a graph network selects a relay and a channel” describes a solution. “Given the available links and the packet deadline, the controller must select a relay and a channel” states the decision. Describe the network where the reader needs to know how the candidates are compared.

### Learned prediction or generation

Start with the quantity produced and its use. Give the reader a path through the model, not an inventory of layers. Use short run-in headings if the manuscript already uses them.

1. **Representation.** Distinguish what the model predicts from what the system needs. If controls are predicted but trajectories are executed, explain the conversion and the initial state it uses.
2. **Encoding.** Name each input stream, what its encoder retains, and how the streams are fused. “An encoder extracts features” leaves the role of the inputs unexplained.
3. **Decoding and interaction.** Describe the current estimate, the context used to update it and the output. For joint generation, say whose information is exchanged, at which step, and what changes as a result. Distinguish candidate futures from recorded future data.
4. **Sampling and training.** Describe one inference path from initialization to output. Then identify the supervision for each training branch, which components participate and which parameters receive gradients. Distinguish bypassing a component from running it with frozen parameters. A loss on executed motion needs a stated path back to the predictions it trains.

Explain standard operations by their function. Spend space on the nonstandard connection, its purpose and its consequence for the next step. Report exact layer sizes and routine settings in the designated setup section when needed.

### Selection and constrained optimization

**Selection** answers which option will be acted on. Define a candidate, exclusions, the quantities used to rank feasible options and the selected output. If two choices depend on each other, explain why a good choice of one can rule out the other. Distinguish a hard exclusion from a lower score. Explain each score by what is measured and how it affects selection. Expand only terms whose names do not make the distinction clear.

**Optimization** begins with what has already been decided. State the reference, the variable that can change, the objective and the feasibility constraints. Explain what increasing a weight favors, not what the experiment is guaranteed to show. Distinguish the objective from the solver: what is proposed, which proposals are rejected, how the rest are compared and what is returned. Give the update rule only when it explains an essential design choice.

A transition can do technical work: “The selected relay and channel remain fixed for the packet. Before each attempt, the controller chooses a transmit power for that link.” This makes both the decision boundary and the update frequency explicit.

### Execution and feedback

Walk through one cycle in time order. State what persists, how much of a plan is applied, what is observed afterward, and which decision is made again. A prediction horizon need not equal the execution interval. Distinguish numerical iterations, feedback during training and feedback from actual execution.

Close the loop in words: what ends the interaction, what happens if the plan becomes infeasible, and when can selection start again? Include only transitions supported by the source. If the draft says “the plan is updated” without identifying what stays fixed, flag that ambiguity instead of inventing a policy.

### When the method enables a comparison

Describe one test from the starting condition to the observation used for analysis. Identify the system under test separately from its inputs and the test environment. Explain how each system receives observations and how its action changes the next state. Matched starting conditions do not imply identical trajectories. Two alternative systems run in separate tests should not appear to control the same trial together.

Name the contrast the procedure makes possible. For example, “The same arrival sequence is replayed under both scheduling rules. Queue lengths then evolve as each rule serves the packets.” This says what is controlled and what is allowed to differ without predicting the result.

## Plan the figures alongside the text

Choose the views the reader needs, not a fixed number of figures. Start each brief with the question that would be hard to answer from prose alone.

| View | Show | Leave elsewhere |
|---|---|---|
| Research overview | The question, the obstacles to answering it and how the framework addresses them. Align the obstacles with the corresponding operations. | Internal model layers, scores and solver steps. |
| Model detail | Separate inputs up to fusion, the evolving representation, the point of interaction and the output used downstream. Branch off training-only supervision. | The full application loop and repeated descriptions of standard blocks. |
| Decision and execution | Alternatives, the selected option, the adjustable variable, the action actually applied and the feedback destination. Mark what stays fixed. | Parameter lists, derivations and empirical performance. |

For a figure plan, specify the reading order, the quantities on important arrows, where branches rejoin, and a caption. A compact vertical model diagram often suits one column. Parallel test paths or a return loop may need two. If a single figure answers both questions legibly, combine the views and omit the duplicate.

Use the figure to show **where** information goes, the prose to explain **why** it is needed, and an equation to specify **how** the decision is made. When the order of repeated updates is itself hard to follow, use a short algorithm in place of a second walkthrough. Keep each label identical to its first use in the text.

In the packet example, draw the selected pair feeding power allocation. A failed attempt with time remaining returns to **power allocation**, not pair selection. A new packet restarts selection. Moving the arrow changes the algorithm. Trace one ordinary case and one exit through the picture and the prose. Check that every arrow exists in the description and every symbol agrees with the equations. For caption and layout conventions, use [Figures and tables](figures-tables.md).

## Equations and notation

- Keep an equation when it defines the task, reveals a transformation, distinguishes choices or specifies what is optimized. Use prose for routine calculations and repeated standard updates.
- State its purpose first. Treat the display as part of the sentence. Use “where” to define new symbols, index ranges and relevant units. Do not repeat the full notation after every display.
- Keep one meaning per symbol and reuse it for the same quantity. Distinguish observed, predicted, proposed and applied values when the difference matters. Check signs, normalization, bounds, time indices, operators and labels against the supplied source.
- Preserve the paper's conventions for vectors, upright labels, references and constraints such as `s.t.`. In a narrow column, break a long display at a meaningful operator rather than shrinking the type.

**Illustrative LaTeX for subsection C**

```tex
The controller selects a feasible relay--channel pair by minimizing
the predicted delay and energy cost,
\begin{equation}
  (r^\star,c^\star)=
  \arg\min_{(r,c)\in\mathcal{F}}
  \bigl(\hat d_{rc}+\lambda\hat e_{rc}\bigr),
  \label{eq:pair}
\end{equation}
where \(\mathcal{F}\) contains the feasible pairs of relay \(r\) and
channel \(c\). At the reference power, \(\hat d_{rc}\) and
\(\hat e_{rc}\) denote the predicted delay and energy per packet.
The weight \(\lambda\) converts energy into delay units.
```

Here the equation explains the joint choice. It does not choose the transmit power or guarantee delivery. Keep the manuscript's original mathematics during a wording edit. If the source and the formula disagree, identify the discrepancy before changing the mechanism.
