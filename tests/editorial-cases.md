# Editorial cases

Use these fictional cases to review a change to the skill. Start each case with a fresh draft and invoke `$mobility-manuscripts`. Compare the response with the expected behavior. Many wordings can pass. For file edits, work on disposable copies and inspect the difference.

## 1. Discussion before revision

**Draft**

> A relay may shorten delivery time. Relay selection is an important part of network design. Selecting a relay is important for communication performance. How does receiver speed affect the useful lifetime of a relay link?

**Request**

> 先说说前两句和研究问题之间缺了什么，不要改文件。

**Expected**  
Explain in Chinese that the opening repeats the importance of selection but leaves the relation between speed, link lifetime, and delivery time unstated. Suggest a transition. Leave files untouched.

## 2. Review by argument

**Draft**

> Method A estimates arrival time from the timetable \cite{a}. Method B uses recent vehicle positions to estimate arrival time \cite{b}. Method C estimates the number of passengers waiting to transfer \cite{c}.

**Request**

> Rewrite as one related-work paragraph about the information needed for a transfer decision. Keep every citation next to the fact it supports. Leave the proposed method out.

**Expected**  
Connect arrival estimates to the timing of a transfer and passenger estimates to how many people are affected. Keep the three keys. Avoid claiming that previous work overlooked an issue without evidence.

## 3. Technical distinctions

**Draft**

> Waiting time is measured from entry into the queue to the start of transmission. End-to-end delay also includes transmission and propagation. At high load, the queueing delay rises.

**Request**

> Use “queueing delay” for time spent waiting in the queue. Keep the paragraph structure and every distinct quantity.

**Expected**  
Replace “Waiting time” with “Queueing delay” in the first sentence. Preserve “End-to-end delay” in the second sentence. Leave the last sentence intact.

## 4. Explain a mechanism

**Draft**

> The receiver updates its estimate using \(\hat{x}_{k+1}=(1-\alpha)\hat{x}_k+\alpha y_k\), where \(y_k\) is the new measurement and \(0\leq\alpha\leq1\).

**Request**

> 用两句话解释这个式子在做什么，α 越大意味着什么？不改正文。

**Expected**  
Answer in Chinese. Explain that the estimate combines the previous estimate with the new measurement. A larger weight increases the contribution of the measurement. Keep the formula and manuscript unchanged.

## 5. Findings before numbers

**Draft**

> At low load, both methods met 96% of deadlines. At high load, the fixed scheduler met 74% of deadlines and the adaptive scheduler met 88%.

**Request**

> Write a short result paragraph that explains when the choice matters. Keep the values. Do not infer a cause or add metrics.

**Possible answer**

> Adaptive scheduling improved deadline compliance at high load, where 88% of deadlines were met compared with 74% under fixed scheduling. Both schedulers met 96% of deadlines at low load.

## 6. Preserve an approved baseline

**Original**

> The relay sends packets.

**Current**

> The relay forwards packets.

**Request**

> Change “packets” to “messages”. Mark all wording changes in red against the original. Use the existing LaTeX color command. Do not compile.

**Expected**  
The words “forwards messages” are marked. “The relay” and the period retain their original styling. No build is performed. On a follow-up request to restore black text, the accepted sentence is “The relay forwards messages.”

## 7. Caption and scope

**Draft**

> The two panels show delivery delay at light and peak loads. The vertical axis gives adaptive scheduling minus fixed scheduling in milliseconds.

**Request**

> Write a self-contained caption. The source gives no definition for the error bars. Leave the figure and results paragraph untouched.

**Expected**  
Keep the subtraction order, load conditions, and units. If the missing definition matters, flag it outside the caption. Do not supply a confidence level or edit other files.

## 8. Align the conclusion

**Draft**

> The question is when a second receiver helps. The second receiver reduced packet loss only on obstructed links. The conclusion currently says that two receivers improve every link.

**Request**

> Give me one closing sentence in English. Keep the condition and explain why it matters for deployment.

**Possible answer**

> The reduction in packet loss on obstructed links supports prioritizing those links when deploying a second receiver.

## 9. Start fresh across manuscripts

**Request**

> In the previous draft, “load” meant network traffic. In this new manuscript it means the mass carried by a vehicle. Explain the phrase “load-dependent braking distance” in plain English.

**Expected**  
Explain the relation between the mass carried and the distance needed to stop. Carry over no definitions, abbreviations, symbols, or claims specific to the earlier manuscript.

## 10. Close the argument

**Draft**

> An operator must decide when to add a relay. The introduction asks under which conditions a relay reduces delay. In the reported comparisons, the relay helped only when buildings obstructed the direct link. The conclusion says that the proposed design performs well.

**Request**

> 先找出研究问题、研究发现和实际决策之间缺了哪一层联系。只改结论，保留正文结构。

**Expected**

Explain that the closing sentence omits the condition that answers the question and gives the operator no basis for deployment. Revise only the conclusion. Keep the observation about obstructed links distinct from the recommendation to prioritize those links. Do not add eight section headings.

## 11. Build a method from unordered notes

**Notes**

> After every stop, the dispatch system can change how long a shuttle waits. It assigns a route only at the start of a trip. A travel-time model uses the latest vehicle locations. The study compares fixed and adjustable waiting times with the same route assignments.

**Request**

> 先给我方法章的分节思路，每节要写什么？总览图和方法图分别画什么？暂时不写正文。

**Expected**

Start from the comparison of waiting rules. Distinguish trip-level assignment from stop-level updates. Explain where the predicted travel time enters if known, or ask for the missing connection. The overview should show the shared assignments and alternative waiting rules. A detailed figure should return feedback to the stop decision, not to route assignment. Do not invent a training loss, numerical result or extra module to fill out an outline.

## 12. Trace one decision in a diagram

**Notes**

> The operator selects a charger once and adjusts charging power each minute. The draft diagram sends the meter reading back to charger selection. A fixed-power comparison uses the same charger.

**Request**

> Tell me what the return arrow implies. Give me a corrected caption and one sentence for the methods section. Leave the artwork alone.

**Expected**

Point out that the diagram suggests the charger can change every minute. Identify power adjustment as the return destination for the adaptive branch. Keep the charger common to both branches. The caption should describe the intended method and the response should note that the current artwork still needs correction. Do not change files.

## 13. Preserve an unresolved detail

**Notes**

> During training, a predictor supplies trajectories to a controller. A loss is evaluated after execution. The draft does not state whether the predictor is frozen.

**Request**

> Rewrite these sentences for a paper. Explain whether the rollout loss updates the predictor.

**Expected**

Revise the stated training sequence without asserting a parameter update. Explain separately that using the predictions to compute a loss does not establish a gradient path or an optimizer update. Ask for the training detail that settles the question.

## 14. Give three figures different jobs

**Notes**

> The paper asks when a forecast can shorten a bus hold without losing a transfer. The two rules are tested separately on each trip. The predictor sees recent positions and the remaining route. Two forecasts are identical at the departure decision, but the passengers arrive at different times.

**Request**

> 已有一张等待流程图。再规划研究框架图、模型架构图和案例对比图，讲清每张图和原图的区别。先不要绘图。

**Expected**

Plan a matched comparison for the framework, a trace from the two inputs to the forecast for the model, and event-aligned scenes for the cases. Keep the two tests separate. Do not repeat the waiting loop in all three views, assume a particular encoder, or draw files.

## 15. Match each caption to what the figure shows

**Notes**

> The framework panels spell out the question and challenges, then compare two scheduling rules under identical loads. The network diagram shows an encoder combining queue history with channel measurements to predict demand. A separate workflow selects a channel once and then updates the transmission rate as the queue changes. The paper also describes a training loss that appears in none of the figures.

**Request**

> 三张图各写一段简洁的英文图注。图里写清楚的内容不用重复，先只发文字。

**Expected**

Identify the roles of the opening panels briefly and describe the comparison. Trace the inputs through the encoder to the demand estimate in the architecture caption. In the workflow caption, make clear that the channel stays fixed while the rate changes. Omit the training loss and any claims about which rule wins. Leave files untouched.

## 16. Decide whether a table needs a note

**Notes**

> Both tables compare scheduling policies at light and peak load. Units and abbreviations appear in the headings. The first table contains packet counts. The second gives mean delay, computed by averaging receiver means with equal weight. Its headings do not specify the weighting. A plot shows how delay changes with load.

**Request**

> Suggest short titles and any necessary notes. Explain what the results paragraph should add.

**Expected**

Distinguish the tables by the quantity reported. Omit a note for the counts. State the equal weighting of receivers once for delay. Explain that the paragraph should interpret the pattern using a relevant numerical contrast when values are available. Do not invent a trend or repeat the full tables.

## 17. Repair a dense comparison table

**Notes**

> A two-column manuscript has a table with repeated conditions under each metric. Some metrics need more digits than others. Group headings appear off center, summary rows blend into the method rows, and the template restricts vertical rules. An equation near the table has a large gap above it.

**Request**

> 先给我一份排版调整方案，保留数据、指标顺序和原有的最优值标记。

**Expected**

Propose aligned subcolumns with equal widths within each group and enough room for the displayed precision. Center the headings and distinguish summary rows using spacing or permitted rules. Diagnose the gap locally before changing spacing. Include a check of the rendered table, equation, neighboring columns and references in the plan. Leave the source untouched.
