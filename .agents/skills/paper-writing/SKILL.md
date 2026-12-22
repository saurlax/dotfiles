---
name: paper-writing
description: Draft, revise, or critique research papers. Use when a manuscript reads like a project log, its contribution is hard to identify, a claim outruns the evidence, or an author needs help with abstracts, figures, experiment narratives, reviewer simulation, or rebuttals.
---

# Write from the evidence

Preserve the author's language, voice, and venue conventions. Keep local edits local. For critique, identify the passage, explain what the reader may infer, and offer replacement wording. For a rewrite, revise the manuscript itself. Consult the [writing guide](../../guides/anti-defensive-writing.md) when available.

Use the techniques below where the draft has the corresponding problem. The paired edits and sample openings use invented data. Linked publications illustrate actual research decisions. Use the manuscript's own facts and wording in the deliverable. The brief quotations illustrate editorial decisions and carry no authority over another study.

## Choose the audience before choosing the opening

For a named venue, check its current call, track, and review criteria before giving submission advice. Read recent papers with the same kind of contribution. Separate formal requirements from editorial judgment. If no target is given, infer the audience from the question and evidence. Use the following lenses selectively. A systems paper at a learning conference may need both an algorithmic argument and a measurement study.

| Audience and example guidance | What to foreground | What to check before making the claim |
| --- | --- | --- |
| Learning methods and analysis · [NeurIPS](https://neurips.cc/Conferences/2026/ReviewerGuidelines), [ICML](https://icml.cc/Conferences/2026/ReviewerInstructions), ICLR | The assumption, intervention, or finding that changes what we know. For theory, state the guarantee and the regime where it improves prior work. | Identify the closest competing explanation. Compare under matched supervision or state which assumptions changed. |
| Vision and multimodal evaluation · CVPR, ICCV, ECCV | The perceptual distinction the task requires and a case where shortcuts give a different answer. | Hold predictable cues fixed. Check whether the evaluation distinguishes the claimed capability from category recognition or dataset priors. |
| Mobile and networked systems · [MobiCom](https://sigmobile.org/mobicom/2026/cfp.html), NSDI, SenSys | The bottleneck, where it occurs, and what the design moves across a component boundary. | Trace one operation end to end. Identify hardware, workload, baseline, and the costs on each side. Separate prototype measurements from projections. |
| Ubiquitous computing · [IMWUT, presented at UbiComp](https://www.ubicomp.org/ubicomp-iswc-2026/imwut-papers/) | The activity or setting, whose experience changes, and which real-world variation the study captures. | Distinguish people, sites, sessions, and repeated observations. Tie claims about use or benefit to evidence collected in that setting. |

### Same evidence, different openings

Suppose a detector was replayed on 120 hours of recordings from 12 homes. Filtering reduced false alarms from 3.0 to 1.2 per hour, recall fell from 94% to 92%, and device-to-hub traffic fell by 40%. Choose the opening that matches the paper's contribution.

- **Learning:** “At the selected operating point, filtering cut false alarms from 3.0 to 1.2 per hour as recall fell from 94% to 92%.” To claim better discrimination, compare at matched recall.
- **Systems:** “Filtering before transmission reduced device-to-hub traffic by 40% in replay of 120 recorded hours.” Follow with the recall cost and device overhead. Traffic alone cannot establish battery life.
- **Ubiquitous computing:** “Across recordings from 12 homes, the detector produced 1.2 false alarms per hour after filtering, down from 3.0.” Show variation across homes if measured. A claim about fewer interruptions experienced by residents requires evidence of exposure to alerts.

Keep the complete trade-off in every version. Change the order of evidence, never the evaluation criteria. If the intended contribution needs an unmeasured outcome, state the narrower supported finding.

## Find the paper inside the project

Before rewriting a full paper, read its main result, the closest comparison, and the result that most constrains the claim. Write a working sentence that answers “What can the reader now explain, choose, or do?” Remove the method name from that sentence. If all that remains is “improves performance,” recover the condition, magnitude, or capability that matters.

Try two plausible claims against the same evidence. Prefer the one that survives the strongest control and explains why the work matters. For a formal paper, trace the claimed improvement to the theorem, assumptions, and limiting case. Keep the working notes out of the manuscript.

**Worked example.** A reference system scores 60%, a redesigned system with a fixed schedule scores 68%, and the same redesign with adaptive scheduling scores 70%. All three use the same test set and resource budget.

- **Weak:** “Our adaptive scheduler improves accuracy by ten percentage points.”
- **Stronger:** “The redesigned system raises accuracy from 60% to 70%. Within that system, replacing the fixed schedule with an adaptive one adds two points.”
- **Editorial decision:** Lead with the system result if the contribution is the redesign. If the paper is about scheduling, lead with the two-point comparison and explain when those two points matter. The eight-point gap includes every other change in the redesign.

## Replace a project log with a sequence of questions

Write the purpose of each section in the margin. If adjacent sections both answer “what did we build next?”, identify the constraint that made the next choice necessary. If the order already follows the argument, preserve it.

### Opening and title

Find the first sentence that could only belong to this study. Try it as the opening and restore just enough context to make it intelligible. Establish the usual expectation with a source or a measured baseline before calling a result surprising.

- **Weak:** “Document retrieval is increasingly important. We introduce a framework with a parser, a reranker, and a verification module.”
- **Stronger:** “Two editions of a manual can give opposite instructions in nearly identical language. In our error audit, the retriever often found the right procedure in the wrong edition.”
- **What follows:** Quantify “often” from the audit if available. Establish whether the right edition was present among the candidates before attributing the error to ranking. A title about edition selection is justified if the evaluation isolates that capability.

### Abstract and method

Keep a number in the abstract when removing it would change the reader's interpretation of the contribution or trade-off. Put implementation settings next to the procedure they reproduce. Introduce a component by showing what information it uses and which failure it can address.

- **Weak:** “Our three-stage model combines a 12-layer encoder, a metadata module, and a novel scoring head to achieve superior accuracy.”
- **Stronger:** “We use the requested edition to filter candidates before ranking them by relevance. On queries that specify an edition, this reduces wrong-edition answers from 18% to 7%, while recall falls from 94% to 92%.”
- **Methods follow-up:** Explain what happens when the edition is absent or ambiguous. Preserve the encoder configuration and the definition of recall in the relevant methods sections.

### First figure and caption

Decide what a reader should notice before choosing the graphic. For a failure pattern, place matched cases side by side, then show how often the pattern occurs. For a new architecture, trace one input through the decision that distinguishes it from the closest design. An illustrative example needs a separate aggregate comparison to establish prevalence.

- **Weak:** “Figure 1. Overview and main results of our framework.”
- **Stronger:** “Figure 1. Both editions contain the same procedure name (left). Across 500 edition-specific queries, filtering reduces wrong-edition answers but also removes some relevant candidates (right).”
- **Check:** Cover the surrounding prose. Can the reader identify the varying condition, the unit being counted, and the direction of the trade-off? If only recall was measured, describe the recall change and leave its cause open.

## Repair claims at the point where evidence runs out

Read the cited examples for the comparison each paper makes possible. The two quoted OpenReview excerpts are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

### An average hides a failure

[Just Train Twice (ICML 2021)](https://proceedings.mlr.press/v139/liu21f.html) reports “accuracy on the worst group” and distinguishes training labels from group annotations used for validation. [Periodic Weak Spots (ICLR 2027)](https://arxiv.org/pdf/2609.36322) varies the position of the same information within a compression window. One study asks who or what is poorly served by an average. The other isolates a coordinate introduced by the algorithm.

When the headline metric pools conditions, look for a variable implied by the method, such as distance from a window boundary. Compare like cases across that variable. Report the denominator and the full tested range. Mark a pattern discovered after inspecting results as exploratory when that affects interpretation.

- **Weak:** “Accuracy stays high across all positions.” The only evidence given is a 92% mean.
- **Stronger:** “Overall accuracy was 92%. It fell to 71% in the final tenth of each window.”
- **Next inference:** To distinguish boundary effects from difficult content, move the same items across positions. Until then, report where errors occurred and leave the cause open.

### The baseline answers a different question

[FlashAttention (NeurIPS 2022)](https://proceedings.neurips.cc/paper/2022/hash/67d57c32e20fd0a7a302cb81d36e40d5-Abstract.html) motivates its design by explaining why lower compute complexity can fail to produce “wall-clock speedup.” The [Matryoshka Language Model Suites discussion (ICLR 2027)](https://openreview.net/forum?id=IgVNSa3MMg&noteId=QRaQKGwcY2) makes a related distinction between “compute-matched and token-matched baselines” when comparing training costs.

Write down what each comparison fixes, what varies, and who pays the cost. Check that baseline and proposed system use the same denominator. Separate measured totals from projections and costs shifted to another stage.

- **Weak:** “Training is 30% more efficient at the same quality.”
- **Stronger:** “With the same training examples, the new model used 30% fewer training FLOPs and scored 89.6% versus 90.0% accuracy.”
- **Next inference:** A claim about quality at fixed compute needs a compute-matched comparison. A claim of equivalent quality needs a justified tolerance and supporting uncertainty analysis.

### An ablation leaves a competing explanation alive

The [VETO comparison (ICLR 2027)](https://openreview.net/forum?id=PPII4JrkqX&noteId=XANwtcT5S0) includes “a matched-dimensional random orthogonal projection” to test whether the choice of subspace matters.

Write down what each explanation predicts for the same control. If both predict the observed drop, the ablation cannot distinguish them. Use a comparison that preserves the rival explanation while changing the proposed mechanism.

- **Weak:** “Removing the selector lowers accuracy, proving it finds meaningful features.”
- **Stronger:** “Removing the selector lowers accuracy. This comparison leaves open whether selecting informative features or simply reducing dimensionality accounts for the gain.”
- **Discriminating control:** Keep the output dimension and training budget fixed. Compare learned selection with random subsets over multiple draws. Report the observed contrast if available. Otherwise list the comparison as a proposed test outside the results.

### A model uses an input, but what did it learn from it?

[Making the V in VQA Matter (CVPR 2017)](https://openaccess.thecvf.com/content_cvpr_2017/papers/Goyal_Making_the_v_CVPR_2017_paper.pdf) pairs the same question with “a pair of similar images that result in two different answers” to expose language priors. This supplies a stronger test for the problem raised in the [SignalLang discussion (ICLR 2027)](https://openreview.net/forum?id=MwFkZWArE4&noteId=BH3LU9FnzX). Shuffling entire recordings changes both activity identity and execution details.

Identify the cheapest shortcut that could answer the question. Hold that shortcut constant while varying the target information. Choose examples with reliable labels for the difference.

- **Weak:** “Accuracy drops when we shuffle audio, proving the model recognizes speaking rate.”
- **Stronger:** “Shuffling audio lowers accuracy, showing that predictions depend on the audio input. Speaker identity also varies across shuffled pairs.”
- **Discriminating control:** Match speaker and transcript across recordings with different annotated speaking rates. Test whether the answer follows the rate. A matched-pair result supports a claim about the tested distinction.

### A prototype result becomes a deployment claim

[WiSee (MobiCom 2013)](https://groups.csail.mit.edu/netmit/6.888/www/papers/wisee.pdf) locates its gesture tests in “an office environment and a two-bedroom apartment.” [BodyCompass (IMWUT 2020)](https://iswc.hosting2.acm.org/iswc20/program/imwut/) reports “over 200 nights of sleep data from 26 subjects” in their homes. Location diversity, observation time, and participant count support different inferences. For a hardware claim, [Passive Wi-Fi (NSDI 2016)](https://www.usenix.org/conference/nsdi16/technical-sessions/presentation/kellogg) separates transmitter power, compatibility with receivers, and prototype implementation.

- **Weak:** “Across 10,000 independent trials, the system proved reliable in everyday use.”
- **Stronger:** “Eight participants performed scripted tasks in two rooms. We evaluated 10,000 windows from those sessions.” Follow with the actual reliability metric, grouped by the unit of intended generalization.
- **Check:** If the split holds out windows from familiar participants, describe performance on those windows. For a claim about new users, check whether participants were held out. For a claim about routine use, look for unscripted observations and report how failures were counted.

## Handle reversals and reviewer objections

When an effect disappears or reverses, keep the original metric and comparator. State where the conclusion changes. If an interval for a difference spans zero, report the uncertainty. A close point estimate alone cannot establish equivalence.

- **Weak:** “Our method consistently wins, with up to a four-point gain.”
- **Stronger:** “Relative to the fixed policy, accuracy changed by +0.2, +4.0, and −0.6 points at low, medium, and high budgets. The largest observed gain occurred at the middle budget.”
- **Scope:** Three settings support that comparison. A general rule for choosing a budget requires evidence across additional conditions.

For reviewer simulation, distinguish demonstrated errors, unresolved questions, and optional extensions. In a rebuttal, answer the exact objection, identify the evidence or textual change, and state what the revised claim covers.

- **Weak:** “We thank the reviewer and have added extensive experiments.”
- **Stronger:** “The original comparison changed both the encoder and the schedule. Table 4 now holds the encoder fixed. Under that control, adaptive scheduling adds two accuracy points. We revised the abstract to attribute the ten-point gain to the full system.”

## Final pass

Read the title, abstract, figures, headings, and conclusion in isolation. Flag any passage that implies a stronger claim than the main analysis. Verify each headline number, comparison direction, unit, quotation, and citation against primary material. Keep material limitations beside the affected result and remove repeated defenses.

For source edits, preserve existing work. Build with the project's established workflow when available. Check cross-references, legibility, overflow, and consistency between prose, tables, and captions. Report substantive changes and unresolved evidence gaps.
