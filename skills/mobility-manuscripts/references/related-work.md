# Related work and citations

## Organize the review around an unresolved choice

Use the research gap in the introduction to decide which comparisons belong in the review. Give each subsection a question that helps explain the study. End by identifying what remains unresolved for the reader facing the original problem.

A useful sequence for a technical review is to establish the capability needed, compare how existing approaches supply it, then identify a remaining difficulty under the conditions of interest. For each paragraph, start with the idea under discussion. Group papers by what they establish. Name a method when its mechanism matters. End at the specific gap when the proposed solution is introduced later.

**Illustrative synthesis**

> A bus holding decision depends on the cost of missing a connection. Schedule-based rules estimate this cost from the published service interval. Real-time estimates can account for a delayed connecting service, but their usefulness depends on how early the delay is detected. A central question is how much notice is needed to change the departure decision.

This example demonstrates organization. A manuscript needs sources for the claims about prior work. Keep the reader's decision visible when moving from a broad topic to one technical limitation.

## Explain a technical choice

- Compare approaches on one common requirement, such as whether an objective can change between deployments. Describe what each mechanism permits and where the requirement becomes difficult to meet.
- If two approaches can be combined, explain how their roles differ. A learned estimate can supply an input to an optimizer. This observation can motivate the combination without claiming that either approach is universally preferable.
- Show why the remaining difficulty matters in the setting under study. Replace “few studies have addressed this important topic” with the unresolved relationship or operating condition.
- A transition should add something. Once a paragraph has established that a distribution can be learned, the next can ask how generated outputs are used. Avoid stating the same question twice at the boundary.

## Keep attribution local

Place each reference next to the claim it supports. Group sources that support the same claim. Separate citations when papers establish different mechanisms. Use author or method names sparingly after the first mention. A later claim may still need its own citation.

For a language-only pass, preserve keys, scope, numbering conventions, and attribution. Moving a citation to the end of a paragraph can accidentally make one source appear to support several claims. Recheck the attachment after merging sentences.

For a requested citation edit, prefer original papers or official publication records. Use the venue's bibliography style for grouping, order, and ranges. In LaTeX, keep symbolic keys in `\cite{...}`. Never type numeric references into the source to force a particular order. For a quoted passage in chat, recover rendered numbers from the corresponding build when available. If unavailable, retain the keys and flag that briefly.

Retain necessary repeated citations, especially for independently read tables or comparisons. Remove adjacent duplication only when attribution remains clear and the user permits citation edits. Keep reference-list maintenance separate from a prose revision.
