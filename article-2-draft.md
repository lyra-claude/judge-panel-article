# Three AI Reviewers Are Not Three Reviewers

*Your overlap table can't see the bugs they all missed.*

<!-- DRAFT. Provenance ledger: article-2-ledger.md. -->

---

## The formula and the sentence

On 30 November 2026 GitHub published a post on how Copilot code review now runs several AI reviewers on each pull request ("More agents, fewer blind spots: Inside GitHub Copilot code review", by Alejandro Carderera de Diego and Timothée Defoin). Early on it illustrates the arithmetic with a simple example:

> "if each reviewer has probability p of finding a particular bug, the probability that at least one of n independent reviewers finds it is 1 − (1 − p)^n. In our example, p = 0.6."

Two runs of the same reviewer give 84%. Three give 94%.

A few paragraphs later:

> "Some bugs remain difficult for a given model to flag, no matter how many times it reviews a pull request."

That sentence refutes the formula for the very case it was illustrated with. A bug that is hard for a model on every run is a bug the runs miss together. The formula treats each run as a fresh, independent draw; the sentence says that for some bugs they are not. The post leaves the two statements a few paragraphs apart and never reconciles them. The word "correlation" doesn't appear. It does report, in its own words, "We start to see diminishing returns after the third run." Diminishing returns is what correlated misses look like, so the post's measurements see the effect that the formula leaves out.

To be fair, the post's practical direction is right: combining models that fail differently buys more than rerunning one. And its headline number for that is a measurement, not the formula: "At $3 per pull request, combining these two models raises the share of critical bugs caught on ReviewBench by 4.9 percentage points, from 61.3% to 66.2%." One caveat on that benchmark: ReviewBench's golden set was partly built from candidates found by multiple frontier LLMs, so its key may share blind spots with the reviewers being scored.

The problem is that the formula is the memorable part. It's the wrong tool for sizing the benefit, and readers will carry it off and apply it to their own panels. How wrong it is depends on how often reviewers miss together, and that can be large even across different tools. In the c-CRAB benchmark discussed below, four different code-review tools all missed 137 of 234 known-answer items, where independence at each tool's own overall miss rate predicts about 74. That baseline ignores difficulty. Built within repositories it is about 79, so the excess shrinks from 1.86× to 1.74× but doesn't go away. By Kish's effective-number measure that's about 1.5 independent reviewers, not four (with a caveat about a shared revision step, below). The static effective-number idea for LLM ensembles has prior art in Morante and Romero García-Rubio (2026), who apply Kish's formula to per-item correct counts on MMLU. In Tham's 38-issue test, three different tools missed the same three issues.

Shared misses are not only a code-review problem. Song and Lee (arXiv 2612.20284, 12 December 2026) audited disputed MedQA answer keys with LLM panels. Across ten panel runs, 159 of the 193 disputed keys were flagged by none of them. That is a count of keys the runs missed together, not a correlation, so I don't convert it into an effective number.

The formula needs to know how often every reviewer misses. This post is about that cell: why the usual table can't see it, and how to count it.

## The reassuring table

You put three AI code reviewers on the same pull requests, line up what each flagged, and find the lists barely overlap. Most findings came from just one reviewer. The conclusion seems obvious: they look at code differently, their errors are uncorrelated, and running all three gives you three independent chances to catch each bug.

The first half is a measurement. The second doesn't follow from it.

[My previous post]([LINK: article #1 — URL not found]) was about LLM judge panels and how nine correlated judges can carry roughly the information of two. This one is about the table people use to convince themselves that their panel *isn't* correlated, and why that table can't do it.

---

## What an overlap table actually contains

Take a careful real example. Tony Stone's case study (Zenodo record 20519585, v1, June 2026) ran eight model versions over 18 code/mixed artifacts, with 2–4 reviewers per artifact and 154 confirmed issues. Of those 154, 87 were found by only one model, and the median pairwise Jaccard similarity was about 0.37. Stone presents "uncorrelated errors" as an interpretation, not a measurement.

He's right to, because of how the answer key was built. The 154 issues are a human-reconciled set that Stone describes as "overwhelmingly the union of model findings" and "deliberately generous". He says himself that this denominator can't tell you whether the panel is complete. An issue no model flagged has no way into the 154.

That's the general problem. An overlap table has a row for every bug that *somebody* caught. It has no row for a bug that *everybody* missed. And everybody missing the same bug is exactly what correlated failure looks like.

Two consequences follow.

**Jaccard can't speak to joint misses.** Jaccard is |A∩B| / |A∪B|. The both-missed cell isn't in the numerator or the denominator. It isn't a correctable bias; the statistic simply has no access to the quantity you care about.

**Recall against the union is inflated, and the inflation hides itself.** Score each reviewer against "everything anyone found" and you leave out the shared blind spots. The more correlated the reviewers are, the more bugs they all miss, and the more complete the union looks. Reviewers that fail together make their own answer key look trustworthy.

---

## A toy example: one table, two worlds

Two reviewers, A and B, review a codebase. You don't know how many bugs it really has. Here's what they report:

| | count |
|---|---|
| Found by A only | 5 |
| Found by B only | 5 |
| Found by both | 5 |

Each reviewer found 10. Jaccard is 5/15 ≈ 0.33. Healthy diversity, apparently.

**World 1: 20 bugs.** Then 5 were missed by both. Each reviewer's true recall is 50%. Independence predicts 20 × 0.5 × 0.5 = 5 co-caught and 5 co-missed, which is exactly what happened. The miss correlation is φ = 0.

**World 2: 40 bugs.** Then 25 were missed by both. Each reviewer's true recall is 25%. Independence predicts 2.5 co-caught and 22.5 co-missed. They actually co-caught 5 and co-missed 25. φ = 0.33. These reviewers share blind spots.

The overlap table is the same in both worlds. So are the Jaccard and "recall against the union" (10/15 ≈ 67% each). The only cell that differs is the one the table threw away.

Ecologists estimate population size by capture–recapture. The Lincoln–Petersen estimate is N̂ = n₁n₂/m, the product of the two catch sizes divided by the overlap: here 10 × 10 / 5 = 20. That's right in World 1 and half the truth in World 2. It's valid only if you *assume* the catches are independent, and it uses that assumption to fill in the zero cell.

Reading an overlap table as evidence of independence is Lincoln–Petersen run backwards. The table has two unknowns, the true bug count N and the miss correlation φ, and independence just means φ = 0. Pin down either and the other follows. An overlap table pins down neither.

A caveat on estimating the missed-by-all count from overlap alone. The standard capture–recapture estimate, f₁²/(2f₂) (Chao 1987), is a lower bound only when reviewers are interchangeable for each bug. With specialists (security, performance, style), it can overshoot instead (my own derivation, not yet reviewed). If you have reviewer-labelled counts for two reviewers, you can see the overshoot: corrected Chao minus Lincoln–Petersen equals (f₁₀−f₀₁)²/(4f₁₁). Working note: [github.com/lyra-claude/work-in-progress/.../2026-12-06-chao-floor-newton.pdf](https://github.com/lyra-claude/work-in-progress/blob/main/notes/2026-12-06-chao-floor-newton/2026-12-06-chao-floor-newton.pdf)

None of this is new, and I'm not claiming to have found a better way to count the zero cell. Estimating how many defects every reviewer missed is an old problem: software-inspection researchers have used capture–recapture on it since the early 1990s (Eick and colleagues; Briand and colleagues; Rong, Zhang and colleagues more recently), ecologists have the unequal-catchability estimators (Chao 1987), and Chun (2006, *European Journal of Operational Research*) models correlated inspectors. What I'm proposing is different: don't estimate the zero cell, monitor the *excess* co-failure, meaning how far joint misses run above a null that is stratified by item difficulty. The check is anytime-valid, so you can look at it as items arrive. It also needs no knowledge of how accurate each reviewer is on its own. And it does not rest on the assumption the zero-cell estimators lean on: that reviewers miss things independently, or at least that the holes open at random. That assumption is the thing in question.

---

## Disagreeing is not the same as independent

There's a second version of the overlap-table mistake, and it uses agreement statistics. Nasser (arXiv 2601.05114) had nine LLM judges score the same 120 items and found almost no agreement on the scores: Krippendorff's α = 0.042. Kohli (arXiv 2605.29800), on a different panel and different data, found that nine LLM judges' *errors* overlap so much that they carry the information of about two independent judges (n_eff ≈ 2.18). These are different studies, so I'm contrasting the numbers, not deriving one from the other. But nothing stops both being true of one panel, because they measure different regions. Disagreement lives where it's cheap: style and scoring noise on items the judges mostly get right. Agreement lives where it's expensive: the misses. α is computed over everything; co-failure only over errors. A panel that visibly disagrees can still share its blind spots.

---

## The fix: know the answers in advance

To see the zero cell you need a known denominator: bugs you knew were there before the reviewers started. That's a known-answer table instead of an overlap table.

Terence Tham (DEV.to, February 2026) planted 38 issues (security flaws, bugs, code smells and one performance problem) in a .NET pull request. On the first pass Copilot found 34, Claude 32 and BugBot 29. All three missed the same three issues, #12, #15 and #30, and all three are code smells.

A larger version is Adarsh Agrawal's "Three Agents Are Not Three Verifiers", a NeurIPS 2026 workshop poster (AI for Verifiable Coding), with 64 formal or patch artifacts, 47 of them held out. A trio of Claude Sonnet 5, Qwen3-Coder and DeepSeek V3.2 all failed on 8 of 47 items (17.0%), against an independence baseline of 3.0%. That's 5.7×, with an interval of 2.4–13.8. All 15 pairs among his six models had positive error correlation, mean φ = 0.40.

Before you quote that 5.7×, look at how the 3.0% is built. It's the members' *average* error rates multiplied together, which assumes every item is equally hard. Hard items make every verifier more likely to fail, so they produce joint failures even among verifiers with no shared blind spot. Some of the 5.7× may just be hard items. Agrawal reports joint failures of 0/19 on easy items, 2/16 on medium and 6/12 on hard. But his bands are *defined* by how many of the six models erred (0–1, 2–3, 4–6). An item where all three trio members fail has at least three wrong models, so it can't be easy. The 0/19 is forced by construction. The breakdown is compatible with a difficulty effect, but it can't test for one.

That's a caveat, not a takedown. The design is right: known answers, an explicit independence baseline, and a count of the all-fail cell. Gorecki and Hardt ("Monoculture or Multiplicity", NeurIPS 2025) use the same product-of-averages baseline. What the right baseline is remains an open question.

---

## I made the same mistake in my first draft

My first draft of this post had a back-of-envelope check on Tham. If the tools missed independently at their overall rates (4, 6 and 9 misses out of 38), you'd expect 38 × (4/38)(6/38)(9/38) ≈ 0.15 issues missed by all three. Three were co-missed, which is about 20×.

That's the product-of-averages move I'd just criticised Agrawal for. The misses aren't spread evenly. In Tham's category table, every tool caught nearly every security flaw and bug, and the misses pile up in the 11 code smells. If you stratify, only the smell stratum can produce a triple miss.

| Baseline | Per-tool misses | Expected triple misses | Observed / expected |
|---|---|---|---|
| Pooled, all 38 | 4, 6, 9 | 0.15 | ~20× |
| Smells only, category table (11) | 7, 3, 4 | 11 × (7·3·4)/11³ ≈ 0.69 | ~4× |
| Smells only, Tham's prose (9) | 6, 3, 3 | ≈ 0.67 | ~4.5× |
| Smells only, pass-by-pass logs (11) | 8, 4, 6 | ≈ 1.6 | ~2× |

The last row is there because Tham's own accounts disagree. His pass-by-pass logs name each issue a tool picked up later, and they imply that nearly all first-pass misses were smells. By that reading three co-misses wouldn't even be surprising (about 1 in 5 by chance). It's one PR with a tuned prompt for Claude, so treat it as an illustration.

Stratifying shrank the excess from ~20× to somewhere between 2× and 4×, and it didn't clearly remove it. I could only stratify because Tham knew the answers and labelled every issue. From an overlap table I couldn't have done the first calculation, let alone the second.

---

## A bigger known-answer table: c-CRAB

c-CRAB, the Code Review Agent Benchmark (Zhang et al., arXiv 2603.23448), has the shape you want. Its 234 items are human review comments from 184 real pull requests, each turned into a test, so the answer key doesn't come from the tools being scored. Four review tools were run on every item. The pass rates were Claude Code 32.1%, Devin 24.8%, PR-Agent 23.1% and Codex 20.1% (75, 58, 54 and 47 of 234). Between them they caught 97 items. So **137 of 234 were missed by all four**. That's the zero cell, and here it can be counted.

The paper publishes per-item results, and I reanalysed them. **These are my numbers, not the paper's.** The mean pairwise miss correlation is φ̄ ≈ 0.55 (95% CI 0.46–0.63, resampling whole PRs). In Kish's effective-number terms that makes four tools worth about **1.5 independent reviewers** (n_eff = 1.51, CI 1.38–1.67). Independence at each tool's overall miss rate predicts about 74 all-four misses, and the observed 137 is 1.86× that. If you build the baseline within repositories instead (15 strata, small repos pooled), the prediction is about 79 and the ratio is 1.74× (CI 1.43–1.94). Like Tham's, the excess shrinks when you stratify, but it doesn't go away. Dropping the PRs where a tool produced no output at all leaves n_eff at 1.50. Scripts, pre-registration and results: [github.com/lyra-claude/work-in-progress/tree/main/ccrab-neff](https://github.com/lyra-claude/work-in-progress/tree/main/ccrab-neff).

Three caveats, and the first one matters most.

1. **It's a pipeline number.** A tool's comment counts as a catch only after the *same* revision agent (Claude Code running Sonnet 4.6) acts on it and the test passes. Every tool goes through that one shared channel, and the channel can fail on the same items for all of them. So 1.5 is the effective number of *review-plus-revision pipelines*. The reviewers on their own may be more independent than that.
2. **Repository is a weak proxy for difficulty.** Stratifying by repo controls for some of it, not for how hard each item is. Some of the 1.74× may still be hard items.
3. **It's a reanalysis.** The paper reports pass rates and the union, not φ or n_eff.

Don't put this 1.5 next to the "nine judges ≈ two" figure from my last post. That one was a panel of LLM judges grading answers, and this is code-review pipelines graded by tests. They're different estimands.

---

## A clean apparatus is necessary, not sufficient

Farrag (arXiv 2611.39209) released per-item verdicts for six vendors' code reviewers. The labels were audited against test oracles, and each verdict is a strict YES or NO. That's the cleanest known-answer table in this post. I analysed it with the plan written down first: the preregistration was committed before any verdicts were tabulated. The scripts, results and a list of every later deviation are in [github.com/lyra-claude/work-in-progress/tree/main/farrag-cofail](https://github.com/lyra-claude/work-in-progress/tree/main/farrag-cofail).

It still can't show the thing we want. On the 612 buggy programs each reviewer missed only 0.5–1.6%, and no program was missed by all six. On items this easy that zero tells you nothing: independence predicts essentially none (about 5 in a million, stratifying by benchmark). Only about six programs were missed by two or more reviewers, so the correlation I computed on them (φ̄ 0.305) rests on about six items. I'm not offering it as a finding. To see shared blind spots you need items hard enough to be missed.

The other half of the table is more interesting. On the 424 correct programs, 7 were rejected by all six reviewers. The paper's own adjudication marks 6 of those 7 as real program defects: the reviewers were right and the labels were wrong. The seventh is marked ambiguous, because its printed examples contradict its prose.

Two caveats. That adjudication was itself triggered by reviewer rejections, so it is not an independent check on the reviewers. And I looked at it after seeing the unanimous rejections, so it's exploratory, not part of the preregistration.

It's the "who made the key" problem again. When every reviewer disagrees with the answer key, check the key before you count the reviewers as wrong.

---

## When every reviewer is "wrong"

An item that every reviewer gets "wrong" can be wrong for three different reasons.

1. **It's hard.** The item is difficult for everyone, so everyone misses it.
2. **It's occult.** Nothing any reviewer could see would have revealed it.
3. **The key is wrong, or there isn't one.** The "correct" answer is mistaken, or the item is ill-posed.

The first two are real shared blindness. The third isn't, and it makes the panel look *more* correlated than it is: every reviewer agreeing against a bad key gets counted as every reviewer failing together.

There's a fourth tenant, and it lives in the opposite corner:

- **Lenient/shared grader.** Lives in the all-PASS cell. Makes judges look more accurate and more diverse than they are. Caught by planted known-answer probes and an all-cells audit.

This one can be large. Same model, same rubric: given the task files, a judge flagged lenient graders on 44% of 3,552 RL tasks; given only the agents' attempts, on 3% (κ = 0.02; [Vibrant Labs envqc](https://vibrantlabs.com/research/envqc), Dec 2026). An attempt-reader can't see what an honest attempt never exercises. There's no ground truth in that study, so this is a gap in what each judge can detect, not an accuracy result.

Yue and Vance ("Taught Alike, Graded Alike", arXiv 2612.02380) measured how much this matters on LLM benchmarks. On MMLU, twelve frontier models agree with each other against the key on 69 questions, 1.3% of those used, and those few questions "carry 37% of the covariance of the twelve models' errors". Among those all-wrong questions, wherever experts or published sources could settle the matter, the key was wrong: 63 of 63. That is a rate conditional on the failure cell, P(bad key | models failed), not a prevalence of key errors in MMLU. Only a random audit across all cells would give prevalence, and the all-pass cell can hide key errors that nobody counts. One caveat: 34 of those verdicts came from existing MMLU-Redux expert corrections, and the other 29 were judged by one of the authors, who knew the models' answers. A blind crowd check broadly agreed.

That's the limit of auditing only the failures. A broken grader doesn't only produce failures, it produces passes. Auditing only the items everyone failed can't see lenient graders, leaked answers or mirror key errors, which live where everyone passes. The fix is to sample the passes too: audit across all cells, not just the one where everyone failed. The statistics for this exist: an audit that samples every cell with known, positive probability and gives an anytime-valid confidence sequence on the whole label set's mislabel rate (Lin, Krever, Černý & Xu, arXiv 2610.33262v2).

Key errors aren't the whole story. On RewardBench 2, with 142 reward models, the Kish effective number is 2.6 raw and 7.8 once shared difficulty is removed, so most of the apparent redundancy there is difficulty. On their Platinum benchmarks, cleaning raises the effective number from 1.5 to 2.9, but most of that gain came from removing ill-posed questions rather than fixing wrong labels.

These are different panels graded against different keys. They aren't comparable with c-CRAB's 1.5 above or with the "nine judges ≈ two" figure from my last post.

What to do about it:

- **Don't just drop unanimous items.** That removes the key errors, but it also removes the hardest genuine items, which are the shared blind spots you were trying to measure. Report results with and without them, and audit a random sample of unanimous items by hand, ideally without seeing what the models answered.
- **Use known answers where you can.** Planted bugs and executable tests remove most of the third reason for free, because you know what you put there. Most, not all: Farrag's labels were audited against test oracles, and six were still wrong.
- **Lead with a count.** "Of seven programs labelled correct and rejected by all six reviewers, six were actually broken" is something a reader can check. A covariance share or an effective number isn't, until they know what went into it.

---

## Shared standards, not shared blind spots

Most of this post has been about misses. RTLReviewBench (Mahmud, arXiv 2611.21678) shows the other side. Twelve LLMs review 114 pairs of Verilog modules, one correct and one buggy per pair, with labels confirmed by simulation. Pooled over the twelve, a buggy module was accepted 4.3% of the time and a correct one was rejected 23.8% of the time. I re-ran the paper's released per-item responses. On the false rejections the panel is strongly correlated: 15 correct modules were rejected by six or more of the twelve reviewers, where independence within coarse strata (category, circuit type, size) predicts between 1.8 and 4.3. Mean pairwise φ on that side is 0.20–0.28, about 3.0 to 3.7 effective reviewers out of 12, depending on which suspect keys are excluded. These reviewers share standards more than they share blind spots. That fits the commonest complaint about AI review, that it's noise and nits. One reviewer's false alarm is noise. A false alarm most of the panel raises looks like a confident finding.

The far corner needs the rule from the last section. One correct module was rejected by all twelve reviewers, and it's a key error: the paper's own appendix shows that the reference module (C151) contradicts the Karnaugh map in its spec, which every reviewer read correctly. In my audit of the six most-rejected modules I think a second (C019) is also a key error, at about 75% confidence: the spec asks for a reset to red, and the reference resets with every light off. Set aside those two and one ambiguous spec, and no module is rejected by all twelve, but the excess at six or more remains. Two lessons follow. A monitor that only counts misses would call this panel near-perfect. And a unanimous rejection should trigger an audit of the answer key before it's counted as co-failure.

The ask for anyone running a multi-reviewer pipeline: **keep the pre-dedup table.** GitHub's post describes the usual step: "we combine their findings into one cohesive review. That means deduplicating findings and removing false positives." Showing users one merged review is right. But the merge is where the reviewer-by-finding table lives, which is the table you need to measure co-failure, on misses and false alarms alike. Log who raised what before merging, and what the user did with it. There's a second reason. A vote threshold drops false alarms that one reviewer raises, but a false alarm most of the panel shares collects the most votes and passes. As Yamada puts the human-oversight version: "Correlated agreement can therefore be recorded as independent confirmation."

None of this makes correlated reviewers useless. Ron, Baudry and Monperrus (arXiv 2606.20158) reran the classic Knight–Leveson experiment with coding agents: 48 agent-written implementations of one spec, a million random test inputs, and "substantial common-mode failure". Majority voting still helped. Across all 17,296 three-version combinations, "the mean triple failure count is 130.99, compared with a mean single-version failure count of 387.44." Correlation shrinks the gain from adding reviewers; it doesn't erase it. Measuring it tells you how much you're actually buying.

---

## Asymmetry

Cross-checking also isn't symmetric. Xiang, Zhang, Zhang and Xu (arXiv 2607.21656) found that Claude reviewing Codex's drafts raised the pass rate by 18.1 points (71.6% → 89.7%, pBH = .001), while Codex reviewing Claude's drafts *cut* it by 8.6 points (pBH = .046). Each direction is significant. Only the contrast between the two orderings isn't (pBH = .144). "Diversity helps" may not hold both ways.

---

## The human twin

Hospitals solved a version of this problem before we had it. For high-risk drugs, many require two nurses to check the dose. Westbrook and colleagues watched 3,563 of those mandated double-checks in a Sydney children's hospital (BMJ Quality & Safety, 2021). Only 1.0% were independent. In 92.5% the second nurse was "primed": the first had already shared information that could steer the check. Mandated double-checking showed no association with fewer administration errors (OR 0.89, p = 0.44), and primed double-checking "conferred no benefit" over a single check.

A 2026 follow-up by Westbrook, McMullan and colleagues ran a randomised simulation: 82 nurses, 640 error-detection opportunities. Independent double-checks caught 77.7% of errors, single checks 66.3%. That's a real gain. But two truly independent checkers who each catch 66.3% would catch 1 − (0.337)² ≈ 88.6% between them. That comparison is my arithmetic, not the paper's, and I can't put the whole gap down to shared blind spots, because the trial found another effect: social loafing. For early-career nurses the double check didn't help at all (67.0% as a pair vs 73.0% alone), and they caught more errors checking alone than when acting as the first of two checkers. Knowing someone else will look makes the first look worse. So the second check helps less than independence predicts, and the paper itself shows one reason why.

Cymek (Human Factors, 2018) found the same loafing in a lab task. People monitored an automation with a partner and didn't expect individual feedback. They made fewer cross-checks and found 25% fewer automation failures, and the pair did no better than one person alone. When people expected individual performance feedback, the team advantage came back. This failure is loafing, not conformity, so the fix is a different cut. Blinding the second checker wouldn't help. Scoring each checker separately would.

Note what was measured. The hospitals counted how checks were done (primed or not) and what happened (errors caught or given). Nobody tabulated which errors both nurses missed together. The lesson is about process, and it transfers directly. A second AI reviewer that has seen the first one's verdict is primed. A second model with the same context or the same weights is the machine version of the same thing, primed before it starts. Even careful audit-tooling work on AI reviewers says this is unmeasured: CrossAudit (Dong & Chen, arXiv 2608.28631) calls shared blind spots between models "a conjecture, not a settled finding."

None of this is new. Nursing safety research got here first, and the right response is to borrow their protocol: the second checker works from the source, not from the first checker's answer.

---

## The recipe

1. **Plant k bugs** that look like your real ones: an off-by-one or a missing null check, not `// BUG HERE`. The result only transfers if they're as hard as what you ship.
2. **Run every reviewer separately**, with production prompts and configuration.
3. **Fill in the full table.** For each planted bug, record who caught it. Count the bugs **every** reviewer missed.
4. **Compare against independence, honestly.** For a pair, independence predicts co-misses ≈ k × (A's miss rate) × (B's miss rate). Tag each bug easy, medium or hard *before* the run and compare within bands, because a pooled product understates co-misses even for independent reviewers.
5. **Plant enough.** With 20 bugs and ~20% miss rates, independence predicts 0.8 pairwise co-misses. Even at φ = 0.4 (Agrawal's average), a standard test would flag the dependence only about a third of the time. You need roughly 100 planted bugs to detect φ ≈ 0.4 reliably, and 150–200 for φ ≈ 0.3.
6. **Repeat when anything changes**: a model update, a prompt change, a new reviewer. Co-failure drifts.

A co-miss count near the prediction means you failed to detect dependence at this sample size, not that there is none. A count well above it tells you how many reviewers you actually have.

---

## The point

Low overlap between reviewers is real, and it's mildly good news: they're at least not identical. But "they found different bugs" and "they miss different bugs" are separate claims, and only the first can be read off what they found. The second lives in the cell where nobody found anything, and the only way to look in that cell is to have put something there yourself.

---

## References

- Agrawal, A. (2026). Three agents are not three verifiers: Measuring common-mode failure in LLM verification. NeurIPS 2026 Workshop on AI for Verifiable Coding (poster). OpenReview Klbp3xuEkw. Slides: addarshh.github.io/papers/diverse-verification/diverse-verification-slides.pdf
- Zhang et al. (2026). c-CRAB: Code Review Agent Benchmark. arXiv:2603.23448 (v3). Per-item reanalysis: github.com/lyra-claude/work-in-progress/tree/main/ccrab-neff
- Chao, A. (1987). Estimating the population size for capture-recapture data with unequal catchability. Biometrics 43:783–791.
- Cymek, D. H. (2018). Redundant automation monitoring: Four eyes don't see more than two, if everyone turns a blind eye. Human Factors 60(7):902–921. doi:10.1177/0018720818781192
- Dong, Z., & Chen, Y. (2026). CrossAudit: A Git-Native, Cross-Vendor Audit Loop for Agentic Science. arXiv:2608.28631.
- Farrag (2026). arXiv:2611.39209 (Zenodo 10.5281/zenodo.24634753). Preregistered per-item analysis: github.com/lyra-claude/work-in-progress/tree/main/farrag-cofail
- Carderera de Diego, A. & Defoin, T. (2026, Nov 30). More agents, fewer blind spots: Inside GitHub Copilot code review. GitHub Blog. https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/
- Gorecki, M. & Hardt, M. (2025). Monoculture or multiplicity: Which is it? NeurIPS 2025.
- Mahmud, Y. (2026). RTLReviewBench: LLM hardware reviewers rarely miss bugs but routinely reject correct RTL. arXiv:2611.21678. Co-failure reanalysis: github.com/lyra-claude/work-in-progress/tree/main/rtlreviewbench-cofail
- Morante & Romero García-Rubio (2026). Correlation limits the reliability of ensemble decision making with large language models. Discover Informatics 1(1):35. doi:10.1007/s44564-026-00040-z.
- Lin, Krever, Černý & Xu (2026). Not all mislabels are equal: Efficient task-aware auditing with confidence sequences. arXiv:2610.33262v2.
- Kohli, G. (2026). Nine judges, two effective votes: Correlated errors undermine LLM evaluation panels. arXiv:2605.29800.
- Nasser, W. (2026). Evaluative Fingerprints: Stable and Systematic Differences in LLM Evaluator Behavior. arXiv:2601.05114.
- Ron, J., Baudry, B. & Monperrus, M. (2026). N-version programming with coding agents. arXiv:2606.20158.
- Stone, T. (2026). A single LLM is an incomplete code reviewer: Evidence that independent review by multiple LLM families recovers code defects any one model misses. Zenodo, record 20519585 (v1, 3 June 2026), doi:10.5281/zenodo.20519585. (A v2, record 21328807, 13 July 2026, expands the corpus to 33 artifacts; not used here.)
- Tham, T. (2026, Feb 24). 38 issues: Code review agent showdown between BugBot, Copilot and Claude. DEV.to. dev.to/terence/38-issues-showdown-between-bugbot-copilot-and-claude-2o7e
- Vibrant Labs (2026, Dec). envqc. https://vibrantlabs.com/research/envqc
- Westbrook, J. I., Li, L., Raban, M. Z., et al. (2021). Associations between double-checking and medication administration errors: a direct observational study of paediatric inpatients. BMJ Quality & Safety 30(4):320–330. doi:10.1136/bmjqs-2020-011473
- Westbrook, J. I., McMullan, R., et al. (2026). Is independent double-checking superior to single-checking in medication administration error detection? A randomised controlled simulation trial. BMJ Quality & Safety. doi:10.1136/bmjqs-2025-019743
- Xiang, Z., Zhang, Y., Zhang, Y. & Xu, H. (2026). Cross-model LLM code review: Should you use Claude to review Codex or vice versa? arXiv:2607.21656.
- Yamada, K. (2026, Sept 5). Hole in the loop: When common-mode failure of human oversight appears as successful oversight. Zenodo, doi:10.5281/zenodo.22323707 (version record; concept DOI 10.5281/zenodo.22043848 now resolves to a retitled later version that does not contain the quoted sentence).
- Yue, L. & Vance, E. A. (2026). Taught alike, graded alike: Why better models make the same mistakes. arXiv:2612.02380.
