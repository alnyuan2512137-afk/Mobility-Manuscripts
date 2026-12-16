# Language and terminology

## Decide what must stay the same

Read the target passage and its neighbors before changing a sentence. Identify the actor, the action, the object, the conditions, and the scope of the claim. Keep distinctions such as observation versus prediction, device versus test setting, and a single run versus an average. Wording that changes one of these distinctions changes the paper.

For a long revision, keep a short working glossary. Build it from the author's decisions and definitions. Start fresh for each manuscript. Show it before editing when the user asks to approve terminology.

| Meaning | Preferred phrase in an illustrative draft | Review in context |
|---|---|---|
| Time a packet spends waiting | queueing delay | waiting time, queue delay |
| Total time from sender to receiver | end-to-end delay | delay, latency |
| Number of packets in a queue | queue length | backlog, queue size |
| Operation that assigns a channel | channel assignment | channel selection, channel allocation |

The last column contains candidates for inspection. A backlog measured in bytes differs from a count of packets. Match the definition before making a replacement. Preserve spelling in official names, quotes, and bibliographic titles.

- Standardize entire phrases, including modifiers, hyphens, capitalization, singular or plural forms, and abbreviations. Follow the manuscript's spelling convention.
- Use the same name for the same object in the question, challenges, proposed approach, contributions, methods, results, captions, and table headers. Check each location within the requested scope. Flag important mismatches elsewhere briefly.
- Define an abbreviation at first meaningful use. Use it again only if it saves repetition. Expand independently in a standalone abstract if required by the venue.
- Prefer repeating a precise technical term to switching among near-synonyms. Use a pronoun only when it has one clear referent.

## Choose a subject and a verb

Give each sentence one main action. Use familiar words even in technical passages. Match the subject to what deserves attention.

| Emphasis | Example |
|---|---|
| Purpose of the paper | This paper examines when a relay reduces delivery delay. |
| Role of a section | This section describes how the relay is selected. |
| Procedure | Packets were transmitted at fixed intervals. |
| Mechanism | The scheduler assigns the earliest slot to the shortest queue. |
| Observation | Queueing delay increased during the morning peak. |

Use passive voice when the procedure or object matters more than the operator. Prefer an active verb when a reader needs to know which component makes a decision. Limit repeated “we” openings. Avoid replacing every “we” with “this paper” or an impersonal passive. Use the present tense for definitions and figure contents. Match the surrounding prose for completed procedures and observations.

## Make vague language concrete

Use these illustrative rewrites only if the source supplies the details.

| Draft | Possible revision |
|---|---|
| The system utilizes auxiliary inputs. | The estimator also uses wheel speed and steering angle. |
| A load-dependent resource allocation adjustment is performed. | The scheduler adjusts the number of slots as the load changes. |
| The controller exhibits a degradation in performance. | The controller takes longer to settle after a load change. |
| This result demonstrates the superiority of the proposed approach. | At peak load, the proposed scheduler reduced queueing delay. |
| It should be noted that these results are only valid under the tested operating conditions. | At the two tested loads, both controllers met the deadline. |

If the inputs are unspecified, ask for the missing detail only when it matters. Otherwise remove the vague modifier or stay at the level the draft supports.

## Keep qualifications useful

Keep a condition when dropping it would extend the finding to another setting, baseline, or population. Use “may” for a proposed explanation and a direct verb for the observation. One well-placed condition usually suffices. Delete repeated defenses against hypothetical criticism, empty intensifiers, and unsupported claims of priority.

Split long clauses at a change of actor or argument. Keep subjects near verbs. Prefer a short sentence to a chain of parenthetical remarks, noun modifiers, or abstract lists. Avoid semicolons, unnecessary quotation marks, and colons used to introduce routine explanations. Leave established technical punctuation intact.
