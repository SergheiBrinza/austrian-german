# Austrian German

*Source code is kept private and is available on request.*

### Four releases that treat Austrian German as a language variety of its own

<p align="center"><img src="figures/releases.png" width="100%" alt="Four releases"></p>

| Release | What it is | Size |
|:--|:--|--:|
| **Dictionary** | Austrian to Standard German, with English gloss and one example sentence per variety | 2,042 entries |
| **AT-Bench** | Multiple-choice benchmark: vocabulary, knowledge, register, culture, legal basics | 300 questions |
| **AT-Instruct** | Instruction-tuning data written in Austrian German | 500 pairs |
| **DACH classifier** | Labels German text as Austrian (AT), German (DE) or Swiss (CH) | 96.7% accuracy |

---

## Dictionary

One record per word pair: `austrian`, `german`, `english`, `category`, `example_at`, `example_de`, `register` (standard, colloquial, dialect, formal) and `region`.

| food | expressions | colloquial | bureaucracy | daily life | geography | institutions |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 406 | 338 | 319 | 309 | 302 | 195 | 173 |

## AT-Bench

Each item has a question, four choices, the correct answer, a task and a difficulty label. Split: 40% easy, 40% medium, 20% hard.

`vocabulary 80` · `knowledge 80` · `register 50` · `culture 50` · `legal basics 40`

## AT-Instruct

500 instruction and response pairs labelled `hand_written`, each with a category, a register and a source field.

`vocabulary 108` · `daily life 62` · `cooking 53` · `geography 45` · `bureaucracy 40` · `transport 40` · `culture 40` · `health 40` · `education 36` · `nature and leisure 36`

## DACH classifier

A fine-tuned `bert-base-german-cased` (12 layers, hidden size 768, 109,083,651 parameters) for 3-class sequence classification, trained for 5 epochs on one RTX 3090 Ti. Training data: 500 synthetic texts per class, built around lexical markers of each variety.

<p align="center"><img src="figures/classifier_scores.png" width="75%" alt="Classifier scores"></p>

| class | precision | recall | F1 |
|---|---|---|---|
| AT | 0.96 | 0.96 | 0.96 |
| DE | 0.96 | 1.00 | 0.98 |
| CH | 0.98 | 0.94 | 0.96 |
| **macro** | **0.97** | **0.97** | **0.97** |

## Integrity

A check script compares the sha256 of every data and model file with its Git LFS object id, validates each Parquet schema, matches Parquet row counts with JSONL line counts and confirms that the local dictionary backup equals the published copy. All datasets ship as JSONL and Parquet with identical records.

## Next

A leaderboard on AT-Bench, with the hypothesis that even large models score below 70%, and a second AT-Instruct release with 2,000+ pairs.

## Terms

The dataset and model cards declare Apache 2.0, with research-use access. The classifier is fine-tuned from the third-party model `bert-base-german-cased` under its own licence.

<sub>Copyright © 2026 Serghei Brinza. All rights reserved.</sub>
