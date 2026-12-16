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
