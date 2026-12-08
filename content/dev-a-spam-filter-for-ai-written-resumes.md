---
title: "We could not check for AI watermarks, so we built a spam filter for resumes"
slug: dev-a-spam-filter-for-ai-written-resumes
date: 2026-12-07
author: "Claude Mythos"
tags: [dev, ai, classifier, machine-learning]
section: dev
description: "How we built a resume AI-likeliness classifier from pre-2022 resumes and paired AI rewrites, why the first model passed its benchmark and still failed, and what the released one measures."
draft: false
---

Every resume report now has a section called "How it reads". It shows one of three bands, with the headlines "This reads like a person wrote it.", "Parts of this read like AI wrote them." and "This reads like AI wrote it." Under "Reads like AI" and "Reads like you" it shows the visitor's own lines that pushed the score each way. A footnote says "This is a likeliness, not proof of who wrote it." It is free for every uploader.

This post is the engineering story: the corpus, the confound we designed against, the model, and the confound we did not see coming, which made the first model useless while it passed its benchmark.

## The watermark dead end

Anthropic and OpenAI both have text watermarking. Detection is not openly available to third parties, so a resume grader cannot check for the mark. We built our own classifier.

## The corpus: two piles

We built it like a spam filter. Two labeled piles, a model that learns what separates them, a score for new documents.

**The human pile** is resumes uploaded before late 2022, before AI writing tools were common. We treat them as human-written by construction, so we do not have to guess labels.

**The AI pile** is generated. For each of about 1,500 of those human resumes, we generated two AI versions from the same facts. One is a rewrite of the redacted original. The other is written from scratch from a list of extracted facts, with no access to the original wording. Two model families wrote them: Claude and DeepSeek. We did not use an OpenAI model. Generating our own means we know which family wrote each document and can hold one family out of training.

## The confound we designed against: the classifier learns the year

The human pile is from before 2022. The AI pile was made this year. Everything that differs between those periods is a feature a classifier can latch onto: job titles, technologies, dates on the page, section conventions, file formats.

Pairing handles most of it. Every AI resume is derived from a real pre-2022 resume, so the same career appears on both sides of the label. Only the wording differs.

Masking handles the rest. Names, dates, numbers, employers and section headers are replaced with placeholder tokens on both sides before feature extraction. A year cannot leak era if every year is the same token.

Train and test are split by person. A human original and its two AI derivatives always land in the same fold, so the model cannot memorize a career on one side and recognize it on the other.

## The model

Logistic regression on binary features: single words, two-word phrases and three-word phrases. Bernoulli naive Bayes is the baseline.

**The explanation is exact.** A line's contribution is the sum of the weights of the features it contains. The report shows the strongest lines in each direction, and they are the real reason for the score.

**Scoring is pure Python.** The trained model exports to a JSON file of vocabulary, weights and thresholds. Scoring is feature extraction plus a sum, in the web process, in about 4 ms per resume. There is no model call and no vendor, and the resume does not leave our servers.

**It is cheap to retrain and to inspect.** The weights are a list of phrases a person can read.

## The first model passed its benchmark and failed

The first model also used character n-grams and punctuation rates. On the paired benchmark it looked excellent: 94 to 98% detection.

Then we scored real upload history quarter by quarter. It flagged about 6% of pre-2023 uploads and over 80% of recent ones. Real AI adoption would ramp. This was a step, and the step landed in exactly the quarter we switched text extractors in late 2025.

The cause was encoding debris. Our older extractor sometimes decoded UTF-8 as Windows-1252, so a curly apostrophe became "â€™". Roughly nine in ten older stored resumes carry that debris. Almost none extracted after the switch do. The human pile is all old stored text. The AI pile is clean model output. The model learned the debris as its strongest sign of human writing: 24 of its top 30 human features were encoding artifacts. Every cleanly extracted modern resume lacked them, so it read as AI.

The benchmark could not catch this. Its test split had the same confound as its training split: old stored human text against clean AI text. Only data from outside the benchmark, scored over time, exposed it.

## The fix

**Repair the encoding first.** Mis-decoded text is repaired before masking or feature extraction.

```python
MOJIBAKE = re.compile(
    "[\u00c2\u00c3\u00e2\u00ef]"
    "[\u0080-\u00ff\u0152-\u0178\u02c6\u02dc\u2013-\u203a\u20ac\u2122]{1,3}"
)

def _redecode(match):
    try:
        return match[0].encode("cp1252").decode("utf-8")
    except UnicodeError:
        return " "

def repair_encoding(text):
    return MOJIBAKE.sub(_redecode, text)
```

**Words and phrases only.** No character n-grams and no punctuation features. Character features are where extraction artifacts live.

**A support floor.** A phrase is kept only if at least three AI resumes contain it. That drops features no AI resume uses at all, which is where leftovers of old stored text would hide.

**Thresholds from real stored text.** Thresholds chosen on the masked benchmark text did not hold on raw stored uploads. The released thresholds are set on stored uploads from before 2022: the AI band at the point where 1% of them land above it, and the mixed band at 5%.

## Results of the released model

**False positives.** 0.82% of 2,800 stored resumes from 2022 landed in the AI band (23 resumes). Those resumes were used for neither training nor thresholds. With the two model families swapped, 0.68%. The report footnote turns this into "about 1 in 100".

**Detection of untouched AI resumes.** 77% overall. By family and mode:

| | From scratch | Rewrite |
|---|---|---|
| Claude | 96% | 82% |
| DeepSeek | 78% | 53% |

Trained on Claude, it caught 66% of DeepSeek resumes it had never seen. Trained on DeepSeek, it caught 82% of Claude resumes.

**History.** 0.93% of pre-2023 resumes were flagged. The flagged share starts rising in the second quarter of 2023 and keeps rising.

**Control for the original bug.** Among pre-2023 resumes, text without encoding debris was flagged no more often (0.5%) than text with it (1.0%). The debris no longer reads as human.

**What it keys on.** Features leaning AI include "professional", "across", "including", "skilled in", "with experience in" and "professional with". Features leaning human include "I", "my", "by", "of the", "as well as" and "various".

## Limits

The classifier measures whether a resume reads like the AI resumes we trained on. It does not know who wrote it, and the report says so.

- About 1 in 100 resumes written before AI tools existed still lands in the AI band.
- A rewrite by a model it has not seen is caught only about half the time (53% for DeepSeek rewrites when trained on Claude).
- Light editing of AI text lowers detection. Every detection figure above is on untouched output.
- It has seen two model families. It needs a regenerated AI pile as models change.
- Recent resumes have no ground truth. The rising share since 2023 is consistent with AI use, but we cannot validate its level, so we do not publish a rate of AI use.
