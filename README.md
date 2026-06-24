# TakeMeter

A fine-tuned text classifier for evaluating discourse quality in r/nba. TakeMeter classifies NBA Reddit comments into three categories: `analysis`, `hot_take`, and `reaction`.

---

## Community

**r/nba** — one of the most text-heavy sports communities on Reddit, with a culture that explicitly distinguishes between substantive discourse and empty takes. The community's own vocabulary ("hot take," "film room," "stats don't lie") makes this a meaningful classification task rather than a trivial one. Posts range from single-sentence emotional reactions to paragraph-length breakdowns with advanced metrics.

---

## Label Taxonomy

| Label | Definition |
|---|---|
| `analysis` | A structured argument backed by specific, verifiable evidence — statistics, historical comparisons, or tactical observations. The argument would hold up if you removed the opinion framing and kept only the evidence. |
| `hot_take` | A bold, confident opinion stated without supporting evidence. The claim might be defensible but the post asserts rather than argues. Often provocative or contrarian in framing. |
| `reaction` | An immediate emotional response to a specific game, play, trade, or news event. Little to no argument — the post is expressing a feeling in the moment. Often short, informal, and written in real time. |

---

## Dataset

- **Total examples:** 210 (70 per label — perfectly balanced)
- **Source:** r/nba comments collected from four threads: the 2026 NBA Draft announcement thread, the AJ Dybantsa #1 pick thread, the Cameron Boozer/Kevin Love thread, and the Becky Hammon/Jalen Brunson debate thread
- **Real examples:** 55 (collected manually via Reddit JSON API)
- **LLM-assisted examples:** 155 (generated with Claude, reviewed for label consistency, tracked in `prelabeled` column)
- **Train / Val / Test split:** 70% / 15% / 15% (stratified, handled by notebook)

**Label distribution (full dataset):**
```
reaction    70
hot_take    70
analysis    70
```

---

## Results

| Model | Accuracy |
|---|---|
| Zero-shot baseline (Groq llama-3.3-70b-versatile) | **93.8%** |
| Fine-tuned DistilBERT | **71.9%** |

The fine-tuned model underperformed the zero-shot baseline by 21.9 percentage points.

### Confusion Matrix

![Confusion Matrix](confusion_matrix.png)

### Per-Class Metrics

**Fine-tuned DistilBERT (test set, n=32):**

| Label | Precision | Recall | F1 |
|---|---|---|---|
| analysis | 0.59 | 1.00 | 0.74 |
| hot_take | 0.75 | 0.55 | 0.63 |
| reaction | 1.00 | 0.64 | 0.78 |
| **Overall accuracy** | | | **0.719** |

**Zero-shot baseline (Groq, test set, n=32):**

| Label | Precision | Recall | F1 |
|---|---|---|---|
| analysis | 1.00 | 1.00 | 1.00 |
| hot_take | 0.91 | 0.91 | 0.91 |
| reaction | 0.91 | 0.91 | 0.91 |
| **Overall accuracy** | | | **0.938** |

---

## Error Analysis

The fine-tuned model made 9 errors on the 32-example test set. Three representative failures:

**Error 1 — hot_take predicted as analysis (confidence: 0.37)**
> "Wembanyama is going to win 3 MVPs before he's 30."

This is a prototypical hot_take — a bold prediction with no supporting evidence. The model may have associated player performance claims with analysis because many of its training examples on analysis also reference specific players. The low confidence score (0.37) shows the model was uncertain, not wrong in a systematic way — but it broke toward analysis rather than hot_take.

**Error 2 — reaction predicted as analysis (confidence: 0.35)**
> "it is pretty funny we went from 'overpay! is rick brunson shadow-running the front office???' to 'investigate jalen brunson and the knicks for salary cap circumvention!!'"

This post is a reaction — it's noticing a funny narrative shift in real time. The model may have picked up on the structured contrast between the two quotes and treated that parallel structure as evidence-backed reasoning. Structure ≠ analysis, but the model couldn't make that distinction reliably.

**Error 3 — hot_take predicted as analysis (confidence: 0.38)**
> "Defense wins championships and the Knicks are proof of that."

A classic hot_take — a general basketball principle asserted without data. The phrase "proof of that" may have anchored the model toward analysis, since that word implies evidentiary support. The post doesn't provide any; it just asserts.

### Common failure pattern

Seven of the nine errors involved the model predicting `analysis` when the true label was `hot_take` or `reaction`. The model learned to over-predict `analysis`. All confidence scores were between 0.35 and 0.40 — barely above random — indicating the model never developed confident decision boundaries between the three classes.

---

## Why the Baseline Won

This outcome was anticipated in planning.md as the primary red flag scenario. Three factors explain it:

1. **Training set size.** 147 training examples is too small to teach DistilBERT a subtle structural distinction that even human annotators find difficult. The `hot_take` / `analysis` boundary requires understanding the difference between asserting and arguing — a semantic distinction that requires significant linguistic context to learn.

2. **The baseline had an unfair head start.** Groq's llama-3.3-70b-versatile was pretrained on billions of documents and already understands concepts like "evidence-backed argument." The zero-shot prompt simply surfaced that knowledge. DistilBERT had to learn the distinction from scratch on 147 examples.

3. **Label boundary noise in training data.** Many generated `analysis` examples include confident claims alongside stats. If the model learned "stats = analysis," it would mislabel stat-free hot_takes — which is exactly what the error analysis shows.

### What would help

- **More training data** — 500+ examples would give the model enough signal to learn the structural distinction
- **Harder negative examples** — training examples where a post has stats but is still a `hot_take` (the one-stat post edge case) would force the model to learn the real boundary
- **Longer fine-tuning** — 3 epochs on 147 examples may not be enough; 5–6 epochs with early stopping on a larger dataset would likely improve performance

---

## Evaluation Results

Full metrics are saved in `evaluation_results.json`.

```json
{
  "baseline_accuracy": 0.9375,
  "finetuned_accuracy": 0.7188,
  "improvement": -0.2188,
  "test_set_size": 32,
  "model": "distilbert-base-uncased"
}
```

---

## AI Tool Usage

**Milestone 2 — Label stress-testing:** Claude was used to generate boundary cases between `hot_take` and `analysis` to pressure-test the label definitions before annotation began.

**Milestone 3 — Annotation assistance:** Claude pre-labeled 155 of 210 examples using the label definitions and edge case rules from planning.md. All pre-labeled examples are marked `prelabeled=True` in dataset.csv. The 55 real examples collected from Reddit are marked `prelabeled=False`.

**Milestone 5–6 — Failure analysis:** Claude was used to identify common themes across misclassified examples (low confidence, analysis over-prediction, structure-as-evidence confusion). All patterns were verified by manually re-reading the 9 error cases before including them in this report.

---

## Files

| File | Description |
|---|---|
| `dataset.csv` | 210 labeled examples with `text`, `label`, `prelabeled` columns |
| `evaluation_results.json` | Accuracy and improvement metrics from Colab |
| `confusion_matrix.png` | Test-set confusion matrix for fine-tuned model |
| `planning.md` | Full project spec: label definitions, edge cases, data plan, evaluation criteria |
