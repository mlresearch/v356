---
title: 'Domain-Adapted Hybrid Mamba–Attention SLM for Legal Billing Review: A Cost-Effective
  Alternative to Frontier APIs'
abstract: 'Outside-counsel legal billing review is a demanding operational task: a
  model must parse messy natural-language invoice lines, check reasonableness against
  engagement letters, rate schedules, and outside-counsel guidelines (OCGs), and emit
  structured JSON over a closed action vocabulary. A deterministic rule engine cannot
  parse the unstructured text; it needs semantic extraction. In the deployed stack
  the LLM acts as that semantic parser, feeding structured facts into an exact Decimal
  calculator that owns all money math; the model never calculates final payable. We
  study whether adapter-only specialization can reproduce that closed vocabulary and
  the underlying rules. We train a rank-256 LoRA adapter (726M params, 5.57% of total)
  on nvidia/Nemotron-Elastic-12B, a 12B hybrid Mamba–attention base, interleaving
  a multi-gigabyte legal-billing corpus 75/25 with Tulu-3-SFT by chat-format supervised
  fine-tuning, targeting the MLP, attention, and Mamba in_proj/out_proj projections.
  For evaluation we use a sequestered 531-record held-out set spanning eight operational
  task families, from document_email_intake to appeal_response_quality. Every input
  arrives as named fields already taken from the invoice or notice, so the benchmark
  tests whether a model applies the review rules to those fields, not whether it can
  parse raw text. Gold labels are not human judgments: they are emitted by the same
  deterministic rule-and-template builder used in production, so the benchmark measures
  rule-reproduction, not superior legal reasoning. Test-set independence is verified
  by SHA-256 over four overlap dimensions (all zero). The adapter matches the gold
  decision on 393 of 531 records (74.0%, Wilson 95% CI 70.1–77.6). On the records
  each model answered, GPT-5.5 scores 421/511 (82.4%), Gemini 3.1 Pro 359/461 (77.9%)
  and Gemini 3.5 Flash 303/531 (57.1%); counting API failures as wrong, GPT-5.5 and
  Gemini 3.1 Pro fall to 79.3% and 67.6%. Paired McNemar tests put the adapter significantly
  below GPT-5.5 ( p = 0.0003), not significantly different from Gemini 3.1 Pro ( p
  = 0.06), and above Gemini 3.5 Flash ( p < $10^{-9}$). At the measured single-stream
  speed (27.8 s per record on one H100 at $2.39/hour) the adapter costs $18.46 per
  1,000 bills, against $6.75–$22.50 for the frontier APIs; batched serving, which
  did not run with this model, would bring a projected $3.32. No model’s audit_state.event
  accuracy can be computed, because the stored replies were cut at 300–400 characters;
  an earlier version of this paper reported that every frontier model scored zero
  on it, which we withdraw, since the gold carries an event on only 213 records and
  the prompts never list the allowed values. The un-adapted base model has not yet
  been scored, so we make no claim about what adaptation added or cost. The harness,
  held-out set, per-record predictions, adapter weights and corpus are available from
  the author on request.'
openreview: 2pCjnSa0pl
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: gattupalli26a
month: 0
tex_title: 'Domain-Adapted Hybrid Mamba–Attention {SLM} for Legal Billing Review:
  A Cost-Effective Alternative to Frontier APIs'
firstpage: 194
lastpage: 211
page: 194-211
order: 194
cycles: false
bibtex_author: Gattupalli, Venkata Sree Karthikeya
author:
- given: Venkata Sree Karthikeya
  family: Gattupalli
date: 2026-12-04
address:
container-title: Proceedings of the {AI} for Law Workshop at {ICML} 2026
volume: '356'
genre: inproceedings
issued:
  date-parts:
  - 2026
  - 12
  - 4
pdf: https://raw.githubusercontent.com/mlresearch/v356/main/assets/gattupalli26a/gattupalli26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
