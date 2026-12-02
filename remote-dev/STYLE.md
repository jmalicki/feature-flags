# Style guide for "Moving development off the laptop"

This essay follows the [style guide of the book in this repository](../STYLE.md) in register, the list of rejected sentence patterns, the opening, the relevance test, figures, sections and sentences, and the review process. The rules below replace or add to that guide for this essay only.

## Register and section structure

- Model the prose on Martin Kleppmann (*Designing Data-Intensive Applications*): formal third-person, plain, technical, specific, confident. American spelling. No contractions outside quotations, and no first-person ("I") or chatty second-person ("you") in the prose. Imperatives are welcome for concrete design and operational steps.
- Present remote Linux servers over SSH as settled, everyday plumbing across published backend engineering organizations rather than a novel technical invention, and do not argue a historical chronology. Acknowledge fairly why smaller teams stayed on laptops when local builds were fast and self-contained, without talking down.
- Reason from the mechanism before naming companies. Order paragraphs inside each section as a causal chain: start with the concrete technical problem or why the simpler shortcut fails, explain the mechanism that addresses it, and then state where that mechanism breaks down. Unpack each step clearly so a reader who does not already share the conclusion follows the logic without compressed shorthand.
- Never open a paragraph on a truism, topic label or transitional generality ("The performance case depends on…", "Each check answers a different question", "Machine time is easier to price", "Google's BeyondCorp goes further"), and avoid strings of paragraphs that open with `-ing` gerund subjects. Start directly on a concrete actor, constraint, mechanism or measurement.
- Keep sentence length averaging roughly 20–24 words with natural variation and a hard ceiling around 42 words. Use ordinary turns ("but", "although", "when", "if", "because", "so") and full stops instead of welding multiple claims together with semicolons, colons, ", while", ", and" or trailing participial clauses. Never close a paragraph on a list of three.
- Prune company roll-calls and empty quotations. Never line up three or four company posts merely to show that a practice is common, and never quote boilerplate. State the practice in plain words and cite only the company, study or incident that supplies a specific measurement, an architectural detail or a non-obvious failure mode.
- Sources are inline Markdown links on the phrase they support, wherever they sit naturally in the sentence. Never park detached citation bundles at the end of a paragraph or parenthetical link labels such as `(first, second)`. Only where inline links would break the flow of a worked sequence or figure, collect them in a collapsible "Sources" block (`<details>`) immediately after the passage.

## Thesis and scope

The essay argues that an organization should do development on Linux servers that engineers reach by ssh, with the editor on the desktop, and should run AI coding agents on those servers with access to internal tools through a gateway, to public code and documentation through a narrow read path, and to data only through a broker. Every section serves that argument.

- The essay is about Linux. Windows remote desktops and Windows virtual desktops are out of scope.
- Machine sizes appear once, as a benchmark of what a developer has at a leading company. The essay does not argue how to size machines.
- Staffing is treated as the main cost. Each recommendation says what a small platform team, down to one engineer, can run.
- BeyondCorp is presented as the far end of a range of sound choices for access, with what it buys. The recommendation is a lighter point on that range.
- The essay is general and names no organization as its audience. Payments and finance examples are preferred where an example is needed, under the same rule as the book: a general engineering reader must keep reading.
- The essay does not cover PCI DSS.

## Evidence rules

These replace the evidence rules of the book's guide.

- Only publicly published material is evidence. Company posts, papers, talks, product documentation, regulators' texts and court filings are the strongest kind.
- Companies do not publish most details of their development machines, so public statements by individuals are accepted: forum comments, personal blogs, podcasts, and public bug reports that show a machine's details. Several independent people saying the same thing is good evidence, and the text says how many ("seven commenters who identify themselves as Google engineers"). A single voice is marked as one person's account.
- Recollections of the commissioner or the author are never evidence. They decide where to look. A fact that only a recollection supports stays out of the essay.
- Vendor case studies are marked as such in the sentence that uses them.
- A complaint in a court filing is an allegation and is written as one.
- Quote only text recorded in the [evidence ledgers](research/) as read in raw text. Everything else is paraphrased.
- The essay takes positions. Where the evidence is thin and the essay recommends anyway, the sentence says once, in ordinary words, that this is the author's judgment or inference. A bet is never written as an established fact, and an established fact is not hedged.
- Each claim keeps the scope of its source: one company's practice, a stated plan, a product's capability and a regulator's guidance are each described as what they are.
