# Pitfalls, in detail

*← [Back to the procedure](README.md)*

Ten failure modes that the [workflow](README.md) is built to prevent, each with a detection method and the cost of missing it. Pitfalls 1–7 were found in the pilot; 8–10 were found in full-corpus coding.

Pitfalls 1–7 share one property: **a single coder plus human review cannot find any of them.** Not because the reviewer is careless — because each failure is internally consistent with the rules as written, so checking the output against the codebook returns "correct."

Every number below comes from one study: Chinese-language government documents of an environmental review process. Pitfalls 1–7: a 163-unit pilot, September 2026. Pitfalls 8–10: the full corpus of 1,450 units from 8 cases, September–December 2026. Claude as the production coder, ChatGPT (GPT-5.6) and Gemini (3.1 Pro) as independent validators. One corpus, one language, two vendors. Treat the numbers as existence proofs, not as effect sizes.

Each section describes one failure and how to check for it. The workflow that puts those checks in order is in the **[README](README.md)**.

---

## 1. Your value domain is missing the cell for "no evidence either way"

A code's value set is usually written by imagining the cases you have seen. If your categories are `adopted / partially adopted / not adopted`, all three presuppose that the record says something. The common case in many corpora is that the record says nothing at all — the demand was raised, and the response simply does not mention it.

With no cell for that case, it collapses into the nearest one. Here it collapsed into `not adopted`, which is not a neutral error: it converts silence into refusal, and silence and refusal mean opposite things.

**Detection.** For each coded value, write the sentence "the evidence for this is ___." If one of your values completes that sentence with "there is none," it is doing double duty. Then count: of the units assigned the suspect value, how many have a quotable piece of evidence in the record?

**Observed.** Of 91 units coded `not adopted`, 22 (24%) carried explicit refusal with reasons. The other 69 (76%) had no trace of any kind. In the first outside test, agreement on this dimension was 8.7% (2 of 23 units). After `no traceable outcome` was added as a fourth value, the next test gave 90% (18 of 20). Documents and test model also changed between the two, so the gain cannot be credited to the new value alone; over the full 100-unit test, agreement was 65%.

**Cost of missing it.** The original distribution supported the finding "76% of demands were rejected." That finding was an artifact of a missing cell.

---

## 2. A self-consistent error looks like a correct one

You write a codebook. You code with it. You review your own coding against it. Everything matches, because you are applying the same reading of the rules that produced the coding.

This is not a diligence problem and more review does not fix it. Human review detects *inconsistency* — the same situation coded two ways. It cannot detect a *consistent misreading*, because consistency is the only thing it checks.

**Detection.** One independent coder who did not help write the codebook, given the codebook text and nothing else. Not a second opinion from someone you briefed; the point is that they have access only to what a stranger would have.

**Observed.** Failure mode 1 sat undetected through the author's full review pass. It surfaced on the first run by a coder who had only the document.

**The distinction worth keeping.** A coder who helped write the manual encodes its *intent*. A coder holding only the text encodes its *letter*. The gap between them is the reproducibility of the manual — and reproducibility is a property of the letter, because the letter is all anyone else receives.

---

## 3. Running batches in one session changes the output

Split a corpus into batches and run them sequentially in one conversation, and the coder begins matching its own earlier output rather than re-reading the rules. Later batches show falling variance — which looks like the model settling down, and is in fact the model copying itself.

**Detection.** Re-run two batches from the middle and end of the sequence in fresh sessions. Compare each against a researcher-verified baseline. If the fresh runs disagree with the sequential runs, the sequential runs are path-dependent.

**Observed.** Same model, same prompt, same data; only the session differed.

| batch | same session | fresh session |
|---|---|---|
| 5 | 25% | 70% |
| 8 | **0%** | **100%** |

Batch 8 in the sequential run returned a single value 20 times out of 20, zero variance.

**Implication.** Per-batch isolation is a requirement, not a preference. This also means an API loop is methodologically *safer* than manual pasting, not just faster: each call is a cold context by construction.

---

## 4. Sampling audits cannot see systematic defects

A stratified sample is built to estimate a rate. Technical and consistency defects are not distributed at a rate — they cluster, in one file format, one document type, one node created late. Random sampling is at its weakest precisely where defects are concentrated.

**Detection.** Run both. A sampling audit for judgment, a full programmatic scan for anything a rule can express:

- does any quote contain a field delimiter from the source table?
- is every code in the permitted set?
- does any code have zero units?
- does every value that requires negative evidence have a non-empty evidence field?
- are there impossible combinations across dimensions?
- does any quote start mid-sentence or end without terminal punctuation?
- do any two units share an ID, or identical text?

**Observed.**

| defect class | total | found by 30% sample | found by full scan |
|---|---|---|---|
| quote contaminated by adjacent table cell | 14 | 6 | **14** |
| code misassignment | 5 | **0** | **5** |

**These two methods see different things and neither substitutes for the other.**

---

## 5. A quote that passed through the model is not a quote

If the coder outputs the quoted text, you cannot prove the text is verbatim. The model may silently normalize, truncate, or smooth it, and the failure is invisible — a plausible paraphrase reads exactly like an accurate quotation.

**The fix is structural, not a matter of instruction.** Have the model output only a *locator* — the first 15–30 characters, copied exactly. A program then finds that string in the source file and extracts the span by character offset, with the end determined by explicit boundary rules (terminal punctuation, enumeration markers, table delimiters).

The quoted text then never passes through the model at all. It is a slice of the file. Fidelity stops being a matter of trust.

**Detection, if you already have model-emitted quotes.** For each one, check that it occurs in the source file as an exact substring after whitespace normalization. Anything that fails is either a paraphrase or an extraction error; both matter.

**In production.** For tables that span pages and cells, locating by offset became brittle. The full corpus instead had the coder copy each quote verbatim and a program check every one for an exact match in the source; any miss went back. Either way, the rule is the same: no quote enters the dataset until it has been checked against the source, by program wherever the source has a text layer and by eye for scanned pages.

**Observed.** Before the boundary rules, 23 of 163 evidence quotes contained a table field delimiter, meaning they had run past the cell boundary into an adjacent cell — in several cases absorbing the *next* unit's text into the current unit's evidence, which inflates how responsive the record appears. After: 0 of 163.

---

## 6. Validating a codebook on the data that shaped it measures nothing

Codebook revision is fitting. Each rule you add after seeing a disagreement fits the rule to that case. Measure agreement afterwards on the same material and you get a number that reflects the fitting, not the codebook.

Split before you begin — by document, not by unit, and stratified by document type: a development set you may revise against, and a held-out set you may not touch. Validate on the held-out set once.

Units from one document share context, and often share a single response. Split at the unit level, and a rule learned from one unit is effectively tested on its sibling.

**If it fails, there are two legitimate options and one that is not.**

- **Record the gaps as limitations** and keep the codebook as it stands.
- **Revise, then test again on new clean data.** The held-out set is spent the moment you revise in response to it — you cannot un-see it — so the re-test needs data the codebook has never been shaped by. The first production batch is the natural source, provided the *test coder* codes it; see gate 2 in the [README](README.md).
- **Not legitimate:** revise, and re-test on the same held-out set. That is fitting with extra steps.

**Observed.** 100 units were used for revision; 63 were never used for it. (The 63 were held out at unit level, after initial pilot coding — looser than the by-document split above.) Measured on the 63:

| dimension | agreement |
|---|---|
| acknowledgement | 90.5% |
| category assignment | 71.4% |
| outcome | 69.8% |

Two of three fell below the thresholds. Three criterion gaps were identified. The first option was taken: **none were fixed**, and the version that followed changed no coding criterion; it added the limitations to the record.

**Why reporting the low number is the right trade.** A codebook reported at 90% after fitting to all available data tells a reader nothing. One reported at 69.8% on data it never saw tells them exactly how much to trust it.

---

## 7. Two models agreeing is not intercoder reliability

The temptation is obvious: run two models from different vendors, compute kappa, report it as reliability. It does not hold, for three independent reasons.

**They are not independent.** Kappa assumes two independent judgments. Commercial LLMs share overwhelming training data and inherited conventions. Different vendors reduce the correlation; nothing available removes it.

**Agreement is not correctness.** Two models can converge on the same misreading of the same rule. A high agreement rate is then *bad* news, and harder to notice than disagreement would have been.

**Humans defer to consensus.** Where two models agree, a reviewer treats the item as settled and moves on. Shared blind spots become exactly the items nobody checks.

**What to do instead.** Name the roles by function, not by model count:

| role | definition |
|---|---|
| **production coder** | codes the full corpus; output enters the dataset |
| **auditor** | the researcher; stratified sample; final authority on every unit |
| **validation coder** | holds the codebook text only; output never enters the dataset, used solely to measure reproducibility |

Report two separate figures and never merge them: researcher-vs-production-coder disagreement (an audit statistic), and researcher-baseline-vs-validation-coder agreement (a reproducibility statistic). Neither is intercoder reliability. Say so.

**A related inference that does not hold.** "The researcher is accountable for the coding" does not entail "the researcher must code every unit by hand." The first is a claim about responsibility, the second about execution. Hand-coding at scale is not more consistent than a rule-following machine — it is less. Authority is exercised through the audit and the final judgment, not through volume.

---

## 8. A category tree built on one case will not fit the next

A pilot on one case produces a tidy second-level category list. It feels like a finding about the domain. It is a finding about that case.

**Observed.** The pilot produced 37 second-level categories from one road project. The first new case, an industrial park, raised water allocation, farmland and jobs; none had a home, and three new categories were needed after a single case. Forcing them into the nearest existing category would have made every later case look like the first.

**The fix.** Code only the level that theory fixes in advance (here: environmental, procedural, distributive). Have the coder write a short, source-faithful label for each unit. When all cases are coded, induce the finer categories from all labels at once, and publish the mapping from labels to categories. This is the ordinary first-cycle / second-cycle distinction of qualitative coding (Saldaña), applied to machine coding. The broad level is then a coding decision with its own agreement rate; the fine level is an analytic product you report as such.

---

## 9. "Who counts" is a coding decision

Most codebooks define categories carefully and the population loosely: "claims raised by the public", "minority voices". Then the corpus contains a committee member speaking at a site visit, or an agency of the same government that is the developer.

**Observed.** After coding was complete, a check of speakers' roles found 9 units from members of the deciding committee and 89 from agencies belonging to the developer's own government, all coded as if they were outside voices. Excluding them was correct by the study's own definition, but because it happened after coding it had to be reported as a post-coding clarification, with counts and with its effect on each result.

**Detection.** List every distinct speaker and its role before production coding, and write a rule for every role that could go either way. Keep a flag column for doubtful speakers (here: agency / unknown / other) so the analysis can be run with and without them.

---

## 10. "No evidence" depends on how hard you looked

A value like *no traceable outcome* is honest only relative to a search. Search further and part of it turns into *adopted* or *not adopted*.

**Observed.** A follow-up search of later records for the anchor case changed 29 of 45 such units: 14 to not adopted, 11 to partially adopted, 4 to fully adopted. The comparison cases did not get the same search, so outcome distributions across cases were no longer comparable: the anchor case now looked like the most frequent rejecter, which was an artefact of search depth.

**The fix.** Define the search scope for this value in the codebook (which later documents, which sources) and apply it to every case alike. If that is not possible, compare cases only on dimensions the search does not touch, or on merged values (for example, adopted vs not adopted plus untraceable), and say why.

---

## What this does not tell you

Everything above was observed in one corpus, one language, six document types, with models current in September–December 2026. The detection methods should transfer; the magnitudes should not be assumed to.

Three gaps were left open rather than papered over, and remain open: a criterion for distinguishing proposals from pure inquiries was applied inconsistently in both directions; the boundary between full and partial outcomes was never defined; and the basis for category assignment — by the action demanded, or by the topic discussed — was used consistently in practice but never written down. Each is visible in the section 6 numbers.

The thresholds used here were derived from this study's own audit data and are not transferable. Derive your own, from your own pilot, **before** you start — a threshold set after seeing results is not a threshold.
