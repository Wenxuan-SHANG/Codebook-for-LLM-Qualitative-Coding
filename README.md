# A codebook-first workflow for LLM-assisted qualitative coding

*[日本語の概要](README.ja.md)* · *[Ten pitfalls in detail](PITFALLS.md)* · *[Rule checker: scan.py](scan.py)*

**Use an LLM to code a large text corpus, and end up with a dataset you can defend.** The model does the volume; the researcher writes the rules, checks a sample and decides every hard case; programs check what rules can express. This page describes the workflow as it should be run. It was rewritten after a full study (1,450 coded units, 8 cases) that did not follow it perfectly; [the gaps are listed below](#where-the-study-fell-short-of-this-workflow).

**Start here:** write your scope rules and value sets (gates 0–1), code a small pilot, then try `python scan.py example/sample.csv --codes example/codes.txt` to see what the rule checker catches.

---

## The idea in one paragraph

A prompt is something you tune until the output looks right. A **codebook** is a research instrument: written rules for what a unit is and what each value means, versioned and shown to work for someone who did not write it. The workflow is a series of **six gates**. Each gate answers one question, and you do not pass it until you can show the answer. Everything else (batch sizes, which model, how many rounds) is detail in service of the gates.

```mermaid
flowchart LR
    G0["0 · Scope<br/>what is a unit?<br/>who counts?"] --> G1["1 · Instrument<br/>do the rules say<br/>what you mean?"]
    G1 --> G2["2 · Transfer<br/>do they work for<br/>someone else, on new data?"]
    G2 --> G3["3 · Production<br/>is every unit<br/>coded correctly enough?"]
    G3 --> G4["4 · Freeze<br/>is the dataset fixed<br/>and every change traceable?"]
    G4 --> G5["5 · Conclusions<br/>would the findings survive<br/>reasonable changes?"]
    G3 -. "new case or material type" .-> G2
```

## The six gates

| gate | question | how you show it | pass condition |
|---|---|---|---|
| **0 · Scope** | What is one unit? Whose statements count? What is out? | Written boundary rules with examples, applied to a pilot sample | No unit in the pilot needs a rule that is not written down |
| **1 · Instrument** | Do the rules say what you mean? | An LLM (the **initial coder**) codes a pilot; you check every unit and revise | You agree with the coding, and every value has a defined kind of evidence, including "no evidence either way" |
| **2 · Transfer** | Do the rules work for someone who did not write them, on data they were not fitted to? | A different model (the **test coder**) gets the codebook text only and codes held-out documents; you compare with your own baseline | Agreement meets thresholds fixed in advance, or each gap is recorded as a limitation |
| **3 · Production** | Is every unit coded correctly enough? | Program scan of all units; researcher audit of a stratified ~30% sample plus every boundary case | Audit agreement meets thresholds per material type; systematic errors are fixed in the whole stratum |
| **4 · Freeze** | Is the dataset fixed, and can every change be traced? | One master table built by script; every change is a logged decision; corrections are applied by rerunning the script | Anyone can rebuild the table from sources plus the decision log |
| **5 · Conclusions** | Would the findings survive reasonable changes in judgment? | Sensitivity checks: how many recodes would flip each conclusion; drop one case at a time; move each boundary | The direction of each finding holds, or the reported finding is narrowed |

**Who does what.**

| role | does | never does |
|---|---|---|
| **researcher** | writes the codebook, sets thresholds, audits, decides every escalated case | hand-codes the full corpus (that is the coder's job; it is less consistent by hand) |
| **initial coder** (LLM) | codes everything, in small isolated batches; settles routine doubts by the written rules and earlier decisions | changes a rule |
| **test coder** (a different LLM) | codes from the codebook text alone, for gate 2 | contributes to the dataset |
| **programs** | cut and verify quotes, scan every unit for rule violations, build the master table, compute every number | make judgments |

---

## What each gate guards against

**Gate 0 — decide "who counts" before coding.** The hardest exclusions are not about content but about speakers: in a review process, is a committee member a participant or a decision-maker? Is an agency of the developer's own government a "minority voice"? Settled after coding, each answer moves dozens of units and looks like tuning. → [Pitfall 9](PITFALLS.md#9-who-counts-is-a-coding-decision)

**Gate 1 — complete value sets.** For every value, finish the sentence *"the evidence for this is ___."* A value whose honest answer is "none" is absorbing cases that need a value of their own. In the study, agreement on the outcome dimension was **2 of 23 units** in the first outside test. After *no traceable outcome* was added, the next test gave **18 of 20**. The two tests used different documents and different models, so the added value explains part of that change, not provably all of it; across the full 100-unit test the figure was 65%. → [Pitfall 1](PITFALLS.md#1-your-value-domain-is-missing-the-cell-for-no-evidence-either-way)

**Gate 1 — code the broad level, induce the fine level later.** Fix only what theory gives you (here: three claim types, three acknowledgement levels, five outcome values). Let the finer categories emerge from all coded units at the end. A category tree built on one case did not fit the very next one. → [Pitfall 8](PITFALLS.md#8-a-category-tree-built-on-one-case-will-not-fit-the-next)

**Gate 2 — the letter must carry the intent.** You and the initial coder both read the codebook by its intention, so a consistent misreading passes your check. Only a coder holding the text alone can test the text. Hold out whole documents, not units, and test once. Run gate 2 again for every new case or material type: the first new case in the study missed the threshold on all three dimensions and led to the codebook's last revision. → [Pitfalls 2](PITFALLS.md#2-a-self-consistent-error-looks-like-a-correct-one), [6](PITFALLS.md#6-validating-a-codebook-on-the-data-that-shaped-it-measures-nothing), [7](PITFALLS.md#7-two-models-agreeing-is-not-intercoder-reliability)

**Gate 3 — let programs find what samples cannot.** Defects that come from one rule cluster; a 30% sample misses them. A full scan found 36 problems the audit never saw. Quotes are always verified by program against the source, whoever produced them. → [Pitfalls 3](PITFALLS.md#3-running-batches-in-one-session-changes-the-output), [4](PITFALLS.md#4-sampling-audits-cannot-see-systematic-defects), [5](PITFALLS.md#5-a-quote-that-passed-through-the-model-is-not-a-quote)

**Gate 3 — escalate only what the rules cannot settle.** The coder resolves routine doubts by the written rules and by earlier decisions on similar units, and records which. Only genuinely undecidable cases reach the researcher. Passing every doubt upward turns the audit back into hand-coding.

**Gate 4 — no edits by hand.** The table is an output, not a document. A correction is a new line in the decision log and a rerun. In the study, 134 units in the final table carry a logged researcher decision.

**Gate 4 — search evenly.** "No traceable outcome" means "not found", and what is found depends on how far you looked. If one case gets a follow-up search of later records, either every case gets it or comparisons across cases are flagged. → [Pitfall 10](PITFALLS.md#10-no-evidence-depends-on-how-hard-you-looked)

**Gate 5 — report how fragile each finding is.** For a claim like "category A outnumbers category B", report how many units would have to move for it to fail. Drop each case in turn. Move each contested boundary. Report the direction, not significance tests: the units are not a random sample.

---

## The verification record

![Agreement at each verification check](verification_agreement.png)

Panel a is reproducibility: a test model holding only the codebook text, against the researcher's baseline. In the pilot only acknowledgement passed, and claim type was measured on 37 fine categories rather than the three broad ones used later. In the first new case nothing passed. Those figures are measured against a baseline the researcher corrected in a blind re-judgment of the disputed units; against the uncorrected baseline they were 58.5% (claim type), 68.3% (acknowledgement) and 56.1% (outcome). The lines show the thresholds of the full study. Panel b is the researcher's audit of production coding, by material type. One result fell below threshold (outcome on briefing responses, 86.1%); the errors ran in one direction, *not adopted* coded as *no traceable outcome*, so every unsampled *no traceable outcome* unit in that material was rechecked. The two kinds of figure measure different things and are never merged. Neither is intercoder reliability, and no kappa is computed.

---

## Practical settings that worked

- **Batches of 16–20 units, each in a fresh context** (separate sessions or sub-agents). In one long session the coder starts copying its own earlier answers.
- **Pin one model for production** and record it. Changing models midway is changing coders.
- **Give the coder the full codebook, verbatim.** A summary drops exactly the rules you thought minor.
- **Check each case or material type as it finishes**, not all at the end.
- **Thresholds per dimension, fixed before the test they judge** (90 / 90 / 88% for the full study).

## Where the study fell short of this workflow

The workflow is partly a list of things learned too late. What the study itself did not do:

- **Gate 0 came last.** Speaker roles were checked after coding, and 98 units were then excluded.
- **The hold-out was not clean.** The 63 pilot units were set aside unit by unit after initial coding, not as whole documents beforehand.
- **Gate 2 was run once after the pilot, not for every new case.** The remaining cases were covered by the researcher's audit only, and the last two rule changes were never tested by an outside model.
- **The audit was not blind.** The researcher saw the model's coding while checking it, which tends to raise agreement.
- **The search was uneven.** Only the anchor case got a follow-up search for outcomes.

---

## What changed from the first version of this repository

The [first version](archive/2026-10-first-version/README.md) (October 2026) was written after a 163-unit pilot. Running the full corpus showed what it missed:

| first version | this version |
|---|---|
| A chronology: codebook versions CB(1)–CB(4), loops A–D | Six gates, each with a question and a pass condition |
| Categories fixed from theory and the pilot | Broad level fixed; fine level induced after coding |
| Transfer tested once, in the pilot | Transfer retested for each new case or material type |
| Scope of "who counts" not addressed | Gate 0, before any coding |
| Data handling not addressed | Gate 4: script-built table, decision log, even search depth |
| Ends at production coding | Gate 5: robustness of the conclusions |

---

## Where the examples come from

One study: Chinese-language government records of environmental impact review, 8 cases, 6 material types, 1,450 coded units, coded September–December 2026. Initial coder: Claude (Opus 5.5 for the full corpus). Test coders: Gemini 3.1 Pro and ChatGPT (GPT-5.6, as reported by the app). One language, one policy domain. **The gates should transfer; the numbers should not be assumed to.** Substantive findings will be added after the thesis is examined.
