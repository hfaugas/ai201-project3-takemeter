# TakeMeter: Planning Document

> Write this document before collecting or labeling any data.
> Your label definitions and edge case rules are what you'll use to annotate consistently — the more precise they are, the cleaner the training signal.
> Update the Hard Edge Cases section whenever you encounter a new boundary case during annotation.
> Update this file before starting any stretch features.

---

## Community

I chose r/nba because it is one of the most text-heavy sports communities on Reddit, with a
culture that explicitly values substantive discourse over empty takes. The community has its own
vocabulary for discourse quality — "hot take," "film room," "stats don't lie" — which means the
distinctions I'm measuring are ones that actual participants care about and recognize. Posts range
from single-sentence emotional reactions to paragraph-length breakdowns with advanced metrics,
giving me the variance in text structure and quality that makes this a meaningful classification
task rather than a trivial one.

---

## Labels

**`analysis`**: A post that makes a structured argument backed by specific, verifiable evidence —
statistics, historical comparisons, or tactical observations. The argument would hold up if you
removed the opinion framing and just kept the evidence.

- Example 1: "LeBron's assist-to-turnover ratio this playoffs (3.8) is the best of his career in
  a Finals run — he's actively making better decisions under pressure than in 2018."
- Example 2: "The Celtics switched to zone in the 4th quarter specifically to take away Curry's
  off-ball screens. You can see it in the box score — his shot attempts dropped from 8 in Q3 to
  2 in Q4."

**`hot_take`**: A bold, confident opinion stated without supporting evidence. The claim might be
defensible but the post asserts rather than argues. Often provocative or contrarian in framing.

- Example 1: "Jokic is not a top 5 player all time. People are letting recency bias cloud their
  judgment."
- Example 2: "The Warriors dynasty is completely overrated. They had KD and still almost lost to
  the Cavs."

**`reaction`**: An immediate emotional response to a specific game, play, trade, or news event.
Little to no argument — the post is expressing a feeling in the moment. Often short, informal,
and written in real time.

- Example 1: "THAT DUNK BY WEMBY WHAT IN THE WORLD"
- Example 2: "Can't believe we just traded our best player for a second-round pick. This front
  office is a disaster."

---

## Hard Edge Cases

**The one-stat post**: A post like "LeBron is overrated — his playoff win rate against top seeds
is below .500" sits between `hot_take` and `analysis`. It cites a number but the framing is
accusatory and the stat is cherry-picked for rhetorical effect rather than as part of a real
argument.

**Decision rule**: If the evidence would still support the claim after removing the opinion
framing — if a neutral reader would find the reasoning sufficient — label it `analysis`. If the
stat is decorative (selected to sound credible but not part of a genuine argument), label it
`hot_take`. Single-stat posts with no broader reasoning default to `hot_take`.

**The emotional post with a reason**: A post like "I hate this trade, we gave up a first-rounder
for a guy coming off two knee surgeries" has a reason but reads primarily as venting.

**Decision rule**: If the primary register is emotional and the "argument" is just a grievance,
label it `reaction`. Only upgrade to `hot_take` if the claim is framed as a general assertion
about the team or player beyond the immediate event.

---

## Data Collection Plan

**Source**: r/nba posts and top-level comments collected manually from the subreddit. I will
browse recent game threads (for reactions), the main feed (for hot takes), and dedicated
discussion/film threads (for analysis). I will also use Reddit search with terms like
"actually," "stats," "film," and "overrated" to surface each label type.

**Target distribution**: ~70 examples per label (210 total) to stay balanced. Analysis examples
are harder to find in volume, so I will specifically seek out post-game megathreads and weekly
discussion threads where more substantive posts cluster.

**If a label is underrepresented**: If after 150 examples I have fewer than 50 of any label, I
will use targeted Reddit searches and filter by "top posts" in analysis-heavy threads (e.g.,
r/nba Weekly Discussion, film room posts) before continuing. I will not pad with borderline
examples — I would rather have 180 clean examples than 200 noisy ones.

**CSV format**: A single file with columns `text`, `label`, and `prelabeled` (True for any
examples pre-labeled by an LLM before human review). The notebook handles the 70/15/15
train/validation/test split automatically.

---

## Evaluation Metrics

I will report:

- **Overall accuracy**: to give a single comparable number between the baseline and fine-tuned
  model.
- **Per-class F1**: because accuracy hides class imbalance. If the model learns to always predict
  `hot_take` (the most common label in real r/nba discourse), it can achieve decent accuracy
  while completely failing on `analysis` and `reaction`. F1 catches this.
- **Confusion matrix**: to identify directional errors — specifically whether `hot_take` ↔
  `analysis` confusion is the dominant failure mode, which I expect it to be given the edge
  cases above.
- **Precision and recall per class**: precision tells me if the model is over-predicting a label;
  recall tells me if it's missing a label. These are actionable — low recall on `analysis` means
  I need more analysis training examples.

Accuracy alone is insufficient because this is a 3-class problem with meaningful class structure.
A model that gets `reaction` right but collapses `analysis` and `hot_take` is not useful for the
stated goal.

---

## Definition of Success

**Good enough for deployment**: per-class F1 ≥ 0.65 on all three labels. Below that, the model
is unreliable enough on at least one class that surfacing it to community members would mislead
more than it helps.

**Clearly useful**: per-class F1 ≥ 0.75 across all labels, with the fine-tuned model beating the
zero-shot baseline by at least 10 percentage points on overall accuracy. This would indicate
fine-tuning added genuine task-specific knowledge beyond what a general LLM already captures.

**Red flag**: if the fine-tuned model performs worse than or equal to the zero-shot baseline, I
will investigate for label leakage, class imbalance, or annotation inconsistency before writing
up results.

---

## Anticipated Challenges

1. **`hot_take` / `analysis` boundary collapse**: The model may learn surface features (presence
   of a stat, use of a player name) rather than the structural distinction between asserting and
   arguing. A post that cites one statistic but makes no coherent argument might get mislabeled
   as `analysis` in both training and inference. This is the highest-risk boundary in the
   taxonomy and the one I expect to see most errors on in the confusion matrix.

2. **`reaction` bleed into `hot_take`**: Very short posts expressing strong opinions ("This team
   is cooked") have no evidence but also no specific triggering event — they could be either.
   If I annotate these inconsistently, the model will learn a noisy signal for both labels.
   Mitigation: apply the decision rule strictly — `reaction` requires a reference to a specific
   event; free-floating opinions with no event anchor → `hot_take`.

3. **Class imbalance during collection**: r/nba skews heavily toward reaction content (game
   threads dominate traffic). Without deliberate effort to collect `analysis` examples, that
   label will be underrepresented. I will monitor my running label counts and adjust sourcing
   before I hit 200 examples.

---

## Architecture

```
Data Collection          Annotation               Training Pipeline          Evaluation
────────────────         ──────────               ─────────────────          ──────────
r/nba posts/comments  →  Label each example    →  CSV → 70/15/15 split   →  Fine-tuned model
collected manually       using label defs          Tokenize with               accuracy + F1
into spreadsheet         and edge case rules        DistilBERT tokenizer        per class +
                         (prelabeled column         Fine-tune                   confusion matrix
                          tracks LLM assist)        distilbert-base-            vs.
                                                    uncased (3 epochs,       Zero-shot baseline
CSV (text, label,                                   lr=2e-5,                    Groq llama-3.3-
prelabeled)                                         batch=16)                   70b-versatile
                                                    on train split             prompt → label
                                                    Evaluate on
                                                    locked test split
```

---

## A Concrete Annotation Walkthrough

**Post**: "Tatum played 38 minutes and had 6 turnovers in the fourth quarter alone. That's why
we lost — he can't handle pressure moments."

**Step 1 — identify the register**: The post is frustrated, but it's not a pure in-the-moment
reaction. It's making a claim about a player's general ability ("can't handle pressure moments"),
not just venting about a single play.

**Step 2 — check for evidence**: The post cites a specific stat (6 turnovers in Q4) and a time
range (38 minutes). That looks like evidence.

**Step 3 — apply the one-stat decision rule**: Is the stat part of a real argument, or is it
decorative? The post uses the stat to support the claim "he can't handle pressure moments" — but
one game's turnover count doesn't establish a pattern. The stat is selected for rhetorical
effect. There's no broader comparison, no historical context, no alternative explanation
considered.

**Decision**: `hot_take`. The stat is decorative — it sounds like evidence but doesn't constitute
an argument. The framing is accusatory and the conclusion ("can't handle pressure") vastly
outpaces the evidence.

**Note for annotation log**: This is a boundary case. Record it in the hard cases section.

---

## AI Tool Plan

**Milestone 1–2 — Label stress-testing**: I will give Claude the three label definitions and the
two edge case rules, and ask it to generate 10 posts that sit at the boundary between `hot_take`
and `analysis`. If it produces posts I can't classify cleanly with my current rules, I will
tighten the definitions before annotating 200 examples.

**Milestone 3 — Annotation assistance**: I will use Claude to pre-label a batch of ~100 examples
by providing the label definitions and unlabeled posts. I will then review and correct every
pre-assigned label before including it in the dataset. I will track which examples were
pre-labeled in the `prelabeled` column and disclose this in the AI usage section of the README.

**Milestone 5–6 — Failure analysis**: After running the fine-tuned model on the test set, I will
paste all misclassified examples into Claude and ask it to identify common themes — post length,
sarcasm, specific label pairs, absence of named players or stats. I will verify those patterns
myself by re-reading the examples before including them in the evaluation report.
