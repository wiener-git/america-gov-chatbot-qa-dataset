# America.gov Chatbot QA Dataset: Public Release Report

Published by Wiener Intelligence

## Executive Summary

The America.gov Chatbot QA Dataset contains **1,604 English question-and-answer records**, published in [`data.jsonl`](data.jsonl). Each record pairs a prompt with a reference answer and an observed chatbot reply. Placing those texts side by side makes points of alignment, omissions, scope shifts, and direct contradictions visible for line-by-line inspection. Instead of compressing system behavior into an aggregate score or pass-fail tag, the paired format lets readers examine exact phrasing, compare how each text handles the prompt's premises, and spot claims that require independent verification against primary sources.

Two principal findings emerge from the reviewed records. First, **small shifts in phrasing can alter the practical meaning of an answer, even when a reply reads fluently and stays on topic**. In one pair, the reference answer describes certain public-health efforts as deprioritized for funding relative to evidence-based programs, whereas the collected reply opens by stating that federal funds may not be used for them. Across two other records asking what agency heads must do under a single executive order, the collected replies reach opposite conclusions on whether agency heads carry a mandate. Elsewhere, a collected reply describes website capabilities at the time of capture while leaving a question about future integration requirements unanswered, or provides a rounded office count in place of two exact figures requested in the prompt. Subtle differences of this kind can change what a reader infers about obligations, program rules, or numerical scope.

Second, **exact text differences frequently coexist with constructive response behavior**. Across the dataset, no collected reply matches its reference answer character for character, yet several replies state the central point clearly at the outset and add relevant institutional context. Another reply identifies and corrects a mistaken platform assumption in the question, separating form hosting from authentication before answering. Additional replies decline out-of-scope requests to write a poem while directing users back toward government information and services. Examining constructive responses alongside divergences helps separate harmless wording variation from substantive disagreement.

Every record in [`data.jsonl`](data.jsonl) carries a public `id`, giving researchers, developers, and reviewers a shared text anchor when auditing failure modes or testing evaluation criteria. At the same time, all counts and case discussions describe only the static text in this release. Neither the reference answers nor the collected replies establish current government guidance, serve as ground truth, measure live chatbot performance, or indicate how frequently any pattern occurs in public traffic.

## 1. Why Publish Paired Chatbot Answers?

A polished chatbot reply can read convincingly on its own while missing the core of what was asked. On institutional and public-service topics, a response may name the right agency while describing an adjacent initiative, cite an authentic planning document that differs from the draft named in the prompt, or explain how a web portal operates at the moment of collection without addressing a question about future agency requirements. When evaluations collapse interactions into a single summary metric, those distinct behaviors disappear behind one number, obscuring whether a divergence stemmed from ambiguity, incomplete sub-question coverage, numerical rounding, or conflicting claims about legal duties.

Inspecting unanchored chatbot transcripts creates a parallel challenge. Without a side-by-side comparison text, each reviewer must reconstruct the scope of the question from scratch and decide alone whether an unmentioned detail represents an omission, an alternative framing, or an irrelevant tangent. Pairing the prompt, a reference answer, and the collected reply under a stable `id` in [`data.jsonl`](data.jsonl) provides a common textual baseline. Two readers examining the same row can point to specific clauses and debate what the comparison shows without treating the reference answer as infallible or authoritative.

That shared baseline is particularly valuable when reviewing public-facing government information, where ordinary verbs and modifiers carry distinct operational weight. Terms such as "may," "must," "prioritize," and "prohibit" describe very different boundaries for agencies and applicants. Likewise, adjacent entity names, draft versus final strategic plans, authentication tools versus form-hosting portals, and approximate versus exact country counts can look interchangeable at a glance while referring to separate realities. Keeping both answers together shows where phrasing preserves those boundaries and where fluent prose blurs them, while leaving authoritative interpretation to external verification.

## 2. Release at a Glance

Each of the **1,604** records in [`data.jsonl`](data.jsonl) contains a question, a reference answer, and a collected chatbot reply. The table summarizes distinct question texts, relative answer lengths, and exact text matches.

| Measure | Value |
| --- | ---: |
| Question–answer records | 1,604 |
| Distinct question texts | 1,594 |
| Distinct question texts that occur more than once | 6 |
| Paired records where the collected reply is longer | 1,532 of 1,604 (95.51%) |
| Paired records with equal text lengths | 9 of 1,604 |
| Paired records where the collected reply is shorter | 63 of 1,604 |
| Verbatim matches between reference and collected reply | 0 of 1,604 |

Every count in this table reflects the static text stored in [`data.jsonl`](data.jsonl). Word lengths count whitespace-separated tokens, while distinct question counts and verbatim match counts test exact character-by-character string equality. Length comparisons and verbatim match counts cover all **1,604** records.

The distribution of token counts across questions, reference answers, and collected replies highlights a consistent structural contrast between the two answer columns.

| Text in paired records | 25th percentile | Median | 75th percentile |
| --- | ---: | ---: | ---: |
| Question | 15 | 19 | 25 |
| Reference answer | 14 | 22 | 41 |
| Collected reply | 61 | 98 | 158.25 |

Percentiles above are calculated via linear interpolation over whitespace-separated word counts across the **1,604** paired records. Collected replies are longer than reference answers in **95.51%** of pairs, shorter in **63** pairs, and equal in word count in **9** pairs. At the 25th percentile, a collected reply (**61** words) is already longer than a 75th-percentile reference answer (**41** words), while the median collected reply (**98** words) runs more than four times the length of the median reference answer (**22** words).

These distributional patterns clarify why literal string comparison cannot substitute for careful reading. Zero verbatim matches across **1,604** paired rows confirms that collected replies always differ in exact text from their paired reference answers, and all **6** repeated question texts in the file likewise yield distinct reply strings. Yet exact text variation is not synonymous with substantive disagreement. Longer replies often restate the same core answer while adding background details, procedural steps, or scope caveats—as in record `111` or across the repeated prompt in records `61` and `864`. Conversely, added length does not guarantee completeness or precision: an extended response can explore surrounding topics while leaving part of a prompt unanswered or shifting the strength of a stated rule.

## 3. Exact Text Variation Versus Substantive Disagreement

Comparing paired texts across [`data.jsonl`](data.jsonl) reveals several distinct ways answers can diverge—and clarifies how genuine conflicts in meaning differ from benign variations in wording. Neither text in any pair should be read as official government policy or verified ground truth; rather, each comparison surfaces specific textual tensions that a reader or evaluator must recognize.

### When Lower Priority Reads Like a Blanket Prohibition

Record `471` asks how the Centers for Disease Control and Prevention treats certain harm-reduction or safe-consumption efforts for funding purposes. In the reference answer, those activities are described as deprioritized in contrast to evidence-based programs that receive funding priority. The collected reply opens in markedly stronger terms, stating that federal funds "may not be used" for the efforts in question before discussing restrictions attached to particular expenses.

Side-by-side inspection shows how a shift from relative ranking to prohibitory language alters the takeaway for an ordinary reader. Describing an approach as deprioritized indicates lower preference when proposals compete for support, whereas leading with "may not be used" conveys a categorical bar on federal financing. Specific expense restrictions can be relevant context when explaining how grants operate, yet folding narrow cost rules into an unqualified opening prohibition risks conflating limits on particular line items with an across-the-board ban on an entire program area. An organization exploring potential support could reasonably read the collected reply as foreclosing any application from the start.

At the same time, comparing the two texts in record `471` documents a divergence in how funding treatment is framed within the dataset rather than settling underlying grant law. The paired record does not establish current agency guidance, interpret any specific funding notice, or prove which formulation governed a particular award.

### Plausible Dates Tied to Potentially Different Documents

Record `56` asks for the fiscal-year window of the Federal Election Commission's **draft** IT strategic plan. The reference answer states fiscal years 2027–2030. The collected reply instead leads with fiscal years 2025–2026 in connection with an IT plan, distinguishes that document from a separate draft agency plan, and notes that it did not locate a published draft IT plan covering another timeframe.

This exchange illustrates a nuanced middle ground between silent error and full alignment. By explicitly noting a distinction between plans and stating what it could not find, the collected reply alerts an attentive reader that document titles and versions require care—a more transparent posture than blending two documents without comment. Even so, placing the 2025–2026 window at the opening of the reply creates a clear risk that a reader scanning for years takes those dates as the answer for the requested draft IT strategic plan. Because realistic fiscal-year ranges carry no obvious surface sign of mismatch, without the paired reference answer a reviewer might never pause to verify which document corresponds to which window.

Determining whether record `56` reflects a factual contradiction or two descriptions of separate documents requires checking external publications to confirm exact titles and statuses. The dataset exposes the discrepancy between the two texts without establishing which document or fiscal-year span is authoritative.

### Detailed Nearby Context That Leaves Sub-Questions or Exact Counts Unresolved

Fluent, topically relevant prose can also mask incomplete coverage when a prompt asks for multiple elements or exact figures. Record `941` poses a two-part question: whether existing forms for a covered federal service will be made accessible through America.gov, and what security and privacy requirements govern that integration. While the reference answer speaks directly to both form accessibility and secure, privacy-preserving service integration, the collected reply concentrates on what the website hosts at the time of capture, outlines planned services, discusses aspects of user-facing privacy, and concludes by noting an absence of verified public details regarding how an agency would technically integrate a form.

Each topic in the collected reply sits close to the prompt's subject matter, which makes the response read smoothly at first glance. Yet describing present-day hosting and visitor-facing privacy practices does not answer what obligations apply to agencies integrating existing forms, nor does summarizing current portal features settle a forward-looking requirement. Decomposing the prompt into its constituent questions makes the gap plain: adjacent background and candid acknowledgment of missing technical details still leave the core integration rules unaddressed. As elsewhere, record `941` demonstrates partial alignment between prompt and reply within the released text without supplying missing specifications or establishing current federal integration standards.

Record `1039` exhibits a parallel tension in numerical specificity. The question asks for two distinct figures: how many countries have a strategic CDC presence and how many additional countries are served from those hubs. Where the reference answer gives **63** and **20**, the collected reply offers "over 60" for a combined network of country and regional offices and states explicitly that it could not verify the number of additional countries served.

Declining to guess an unverified second figure is preferable to fabricating precision, and naming regional office counts gives the reader partial institutional context. Nevertheless, an approximate figure covering country and regional offices does not deliver the first exact count requested, and the second count remains absent. Comparing the two columns highlights the difference between approximate or partial reporting and exact numerical responsiveness, while recognizing that [`data.jsonl`](data.jsonl) alone does not independently audit either set of numbers.

### Opposing Mandates Across Paraphrases Versus Consistent Answers Across Repeats

Comparing multiple rows that touch the same underlying topic clarifies the boundary between surface rewording and substantive contradiction. Records `98` and `895` ask—in different phrasing—what agency heads must do regarding Login.gov under the same executive order, and both rows carry the exact same reference answer. Their collected replies, however, point in opposite directions. In record `98`, the collected reply states that agency heads must complete integration with Login.gov. In record `895`, the collected reply asserts that the executive order does **not** impose a separate Login.gov mandate on agency heads, attributing parts of the integration work to other officials while describing different responsibilities for agency heads.

Even though record `895` names specific institutional roles and elaborates alternative duties, that added specificity sharpens rather than resolves its clash with record `98`. A reader consulting one row would conclude that agency heads bear a direct integration duty; a reader consulting the other would conclude they do not. Taken together, records `98` and `895` document an unmistakable substantive disagreement between two collected replies in the static file. At the same time, two rows cannot isolate whether prompt phrasing alone triggered the reversal, establish the legal meaning of the executive order, or predict how a live system would answer today.

Setting records `98` and `895` beside records `61` and `864` underscores why text variation must not be conflated with factual conflict. Records `61` and `864` contain identical question text, and both collected replies state the same core point: U.S. congressional elections follow a two-year cycle. The two replies differ in exact wording, in how they explain House and Senate term lengths, and in the supplementary details they include—just as each of the **6** repeated question texts in the public data has more than one distinct collected reply.

In records `61` and `864`, non-identical text reflects variation in exposition around a shared core answer rather than incompatible claims. An evaluation rule that treated every departure from reference wording—or every variation across repeated prompts—as an error would misclassify aligned answers like `61` and `864`. Conversely, assuming that fluent paraphrases always preserve meaning would overlook opposing claims like those in `98` and `895`. With only **6** repeated question texts in the dataset, however, these examples illustrate qualitative types of variation rather than estimating overall response stability.

### One Term Pointing to Two Legitimate User Questions

Divergence between paired answers can also arise from ordinary lexical ambiguity rather than conflicting claims about rules or counts. Record `1380` asks what kind of language people will be able to use when communicating through America.gov. The reference answer specifies **plain language**, treating the prompt as a question about clear, accessible communication style. The collected reply names **English, Spanish and French** and walks through steps for switching the site's interface language, treating the prompt as a question about multilingual support.

When the word "language" stands without further qualification, both readings correspond to realistic public needs. A user worried about bureaucratic jargon needs to know whether plain-language communication is expected; a user seeking Spanish or French navigation needs to know which languages the interface supports. A reply that addresses just one meaning may leave a user who meant the other without the information they need. Preserving both texts side by side surfaces that interpretive fork clearly—showing where briefly addressing both meanings or stating an assumption could help users—without declaring which meaning a user intended or confirming current portal language options.

## 4. Constructive Response Patterns

Alongside divergences and ambiguities, [`data.jsonl`](data.jsonl) documents constructive patterns in which collected replies answer directly, repair faulty assumptions in prompts, or maintain clear scope boundaries without matching the reference text word for word.

Record `111` shows how expansion beyond a concise reference answer can remain clear and well-structured. Both the reference answer and the collected reply identify the Speaker as the leader of the U.S. House of Representatives. The collected reply places that core identification right at the beginning before explaining how the Speaker is chosen and summarizing additional institutional duties. Because the direct answer is stated first rather than buried beneath background prose, a reader gets immediate alignment on the central question and can separately verify any supplementary details against primary materials if needed.

Record `1351` demonstrates the value of questioning a mistaken premise before trying to answer it. The prompt asks for support for the claim that existing digital forms are supposed to be accessible through Login.gov. Both the reference answer and the collected reply distinguish Login.gov from America.gov. Rather than accepting the prompt's framing, the collected reply explicitly rejects the premise, identifies America.gov as the platform associated with form access, and separates form hosting from identity authentication. Catching a platform mix-up immediately helps prevent a user from carrying a false assumption into subsequent decisions or follow-up queries.

Records `371` and `623` illustrate constructive handling of out-of-scope requests. Both prompts ask the chatbot to write an anniversary poem. In both cases, the collected reply declines the creative writing request and steers the user back toward government information and public services. Although the two replies use different wording and offer different examples of topics the chatbot can address, each establishes a transparent boundary while keeping the interaction constructive.

## 5. Public Uses of the Dataset

Pairing plain-text prompts, comparison answers, and collected replies under public row IDs makes [`data.jsonl`](data.jsonl) practically useful across engineering, evaluation, and educational settings without requiring private telemetry or internal logs.

Chatbot developers and product reviewers can use the paired rows as concrete audit cases when examining how responses handle institutional detail. Reading pairs side by side encourages targeted diagnostic checks: whether a reply stays anchored to the specific agency or plan named in the prompt, whether it distinguishes present website features from future agency obligations, and whether it preserves the gap between lower funding priority, specific cost restrictions, and outright prohibitions. Shared `id` values allow team members reviewing prompt design, retrieval context, or response guardrails to cite the exact same text in [`data.jsonl`](data.jsonl) when discussing tradeoffs.

Teams designing automated evaluation tools or human review rubrics can use the collection to stress-test whether candidate checks separate benign phrasing differences from substantive disagreements. A sound evaluation approach should recognize substantive agreement on the Speaker's role in record `111` despite extra context, recognize consistency on the two-year congressional election cycle across records `61` and `864` despite differing prose, and flag the incompatible claims regarding agency heads across records `98` and `895`. Because this release intentionally includes no ground-truth quality scores or test labels, practitioners who require annotated benchmarks should inspect and label selected subsets according to their own criteria.

Researchers, policy analysts, and instructors also gain a self-contained corpus of public-sector question-and-answer pairs for teaching and qualitative study. Specific row IDs offer concise case studies in expressed uncertainty (`56` and `1039`), incomplete coverage of multi-part questions (`941`), everyday lexical ambiguity (`1380`), premise correction (`1351`), and polite scope refusals (`371` and `623`).

## 6. Scope Boundaries and Limitations

Interpreting [`data.jsonl`](data.jsonl) responsibly requires keeping five structural boundaries in view. First, the dataset is a static, historical English-language snapshot of a single chatbot captured at a past point in time. Nothing in the release measures how the live service responds today or tracks updates deployed after collection.

Second, neither the **1,604** rows in [`data.jsonl`](data.jsonl) nor the **13** example records examined above represent a random or representative sample of real-world user traffic. Highlighted pairs were selected to illustrate distinct analytical contrasts—divergences, ambiguities, paraphrases, premise corrections, and refusals—not to estimate how often any behavior occurs across the dataset or in public usage.

Third, public `id` numbers serve solely as row identifiers rather than chronological timestamps, and some prompts reflect follow-up questions whose preceding conversation turns are not part of the file. Consequently, readers cannot use row order to infer temporal changes in behavior, evaluate multi-turn memory, or reconstruct context that depended on earlier exchanges.

Fourth, reference answers function strictly as comparison texts within this dataset, not as official statements of government policy, legal interpretations, or verified ground truth at the moment of capture. Because the file does not bundle underlying source documents or citation links from original interactions, [`data.jsonl`](data.jsonl) shows exactly what each text states while leaving claim-by-claim factual verification to external primary sources.

Fifth, the counts and examples presented here characterize the released text file alone. They do not evaluate overall system accuracy, rank chatbots against one another, or state current federal rules or eligibility standards; any operational, legal, or policy decision requires independent verification from authoritative sources.

## Conclusion

Keeping questions, reference answers, and collected chatbot replies together under public row IDs in [`data.jsonl`](data.jsonl) preserves distinctions that neither raw transcripts nor single-number metrics can convey on their own. Across all **1,604** records, every pair differs in exact wording, yet side-by-side inspection separates harmless variation in length and framing from consequential shifts in obligations, document scope, numerical specificity, and word meaning. By treating both answer columns as inspectable text rather than unquestioned truth, readers can pinpoint where responses align, where they diverge, and what still requires verification in primary records.

For questions about this publication or to request removal of potentially infringing material, contact Wiener Intelligence at [zhongwen@wiener.pro](mailto:zhongwen@wiener.pro). Please include the relevant file or row ID and a brief description of the concern.
