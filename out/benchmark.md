# Benchmark results

25 questions · generator = MODEL_STRONG (`gpt-4o-mini`) · judge = same model, judge cost excluded

prices (USD per 1M tokens in / out, as recorded per row): strong 0.15 / 0.6 · fast 0.05 / 0.4

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 28% | 0% | 2.50 | 1.0 | 52 / 76 | 0.0001 | 0 |
| flat | 96% | 93% | 1.81 | 1.0 | 1005 / 64 | 0.0002 | 0 |
| agentic | 94% | 92% | 10.64 | 2.2 | 1760 / 1398 | 0.0007 | 0 |
| wiki | 92% | 89% | 1.37 | 1.0 | 961 / 28 | 0.0002 | 0 |
| graph | 86% | 93% | 2.13 | 1.0 | 2517 / 65 | 0.0004 | 0 |
| hybrid | 84% | 98% | 1.79 | 1.0 | 2572 / 61 | 0.0004 | 0 |

## Accuracy by question type

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 0% | 100% | 100% | 100% | 50% | 50% |
| conflict (n=1) | 0% | 50% | 50% | 100% | 50% | 50% |
| cross_component (n=3) | 0% | 100% | 100% | 100% | 100% | 100% |
| multi_hop (n=4) | 38% | 100% | 100% | 75% | 88% | 88% |
| single_hop (n=13) | 35% | 96% | 92% | 92% | 88% | 85% |
| unanswerable (n=2) | 50% | 100% | 100% | 100% | 100% | 100% |

## One-off indexing cost

| index | LLM calls | tokens in / out | LLM time (s) | cost (USD) |
|---|---|---|---|---|
| wiki | 166 | 247441 / 488967 | 2843.7 | 0.2168 |
| graph | 110 | 138431 / 59084 | 925.8 | 0.0562 |

## Per-question scores

| id | type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|---|
| q01 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q02 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 0.5 | 1.0 |
| q03 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 0.5 |
| q04 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q05 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q06 | multi_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q07 | aggregation | 0.0 | 1.0 | 1.0 | 1.0 | 0.5 | 0.5 |
| q08 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q09 | cross_component | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q10 | cross_component | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q11 | conflict | 0.0 | 0.5 | 0.5 | 1.0 | 0.5 | 0.5 |
| q12 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 0.5 |
| q13 | single_hop | 0.5 | 0.5 | 0.5 | 0.5 | 0.0 | 0.5 |
| q14 | cross_component | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q15 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q16 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q17 | multi_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q18 | multi_hop | 0.5 | 1.0 | 1.0 | 0.5 | 0.5 | 0.5 |
| q19 | single_hop | 0.5 | 1.0 | 0.5 | 1.0 | 1.0 | 0.5 |
| q20 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q21 | aggregation | 0.0 | 1.0 | 1.0 | 1.0 | 0.5 | 0.5 |
| q22 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q23 | multi_hop | 0.5 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q24 | unanswerable | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q25 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |

Prices come from PRICE_* in .env at run time (placeholders unless you set them); indexing cost is priced when the index is built. Latency = max(wall time, recorded LLM time): cache hits replay the original call latency.
