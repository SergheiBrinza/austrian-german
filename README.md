# Austrian German

Austrian German is a set of four Hugging Face releases for treating Austrian German as its own language variety: an Austrian to Standard German dictionary, a multiple-choice benchmark, an instruction-tuning set and a classifier that labels German text as Austrian (AT), German (DE) or Swiss (CH). The classifier reaches 96.7% accuracy and macro F1 0.97 on a held-out set of 150 synthetic examples.

## In short

- Dictionary: 2,042 Austrian to Standard German entries in 7 categories, each with an English gloss and one example sentence per variety.
- AT-Bench: 300 multiple-choice questions over 5 tasks, split 40% easy, 40% medium, 20% hard.
- AT-Instruct: 500 instruction and response pairs labelled hand_written, in 10 categories.
- DACH classifier: a fine-tuned German BERT with 109,083,651 parameters, trained for 5 epochs on one RTX 3090 Ti on 1,500 synthetic texts.

<p align="center"><img src="figures/dictionary_categories.png" width="85%" alt="The 2,042 dictionary entries by category."></p>
<p align="center"><em>The 2,042 dictionary entries by category.</em></p>

## What it does

- The dictionary maps Austrian words to their Standard German equivalents. Every record carries a category, a register (standard, colloquial, dialect or formal) and a region, so users can filter for regional or formal vocabulary.
- AT-Bench tests Austrian vocabulary, knowledge, register, culture and legal basics.
- AT-Instruct provides instruction-tuning data written in Austrian German.
- The classifier labels a sentence as AT, DE or CH.

All datasets ship as JSONL and Parquet with the same records.

## Method

- Dictionary: one record per word pair with the fields austrian, german, english, category, example_at, example_de, register and region.
- Benchmark: each item has a question, four choices, the correct answer, a task and a difficulty label. Tasks: vocabulary (80), knowledge (80), register (50), culture (50), legal basics (40).
- Instructions: each record has an instruction, a response, a category, a register and a source field; all 500 records are marked hand_written.
- Classifier: 500 synthetic texts per class, built around lexical markers of each variety. The base model `bert-base-german-cased` was fine-tuned for 3-class sequence classification (12 layers, hidden size 768).
- Integrity: a check script compares the sha256 of every stored data and model file with its Git LFS object id, checks each Parquet schema, matches Parquet row counts with JSONL line counts, and confirms that the local dictionary backup is identical to the published copy.

## Results

Classifier on a held-out test set of 150 synthetic examples:

| class | precision | recall | F1 |
|---|---|---|---|
| AT | 0.96 | 0.96 | 0.96 |
| DE | 0.96 | 1.00 | 0.98 |
| CH | 0.98 | 0.94 | 0.96 |
| macro average | 0.97 | 0.97 | 0.97 |

Accuracy: 96.7%.

Dataset sizes:

| release | records | breakdown |
|---|---|---|
| dictionary | 2,042 | food 406, expressions 338, colloquial 319, bureaucracy 309, daily life 302, geography 195, institutions 173 |
| AT-Bench | 300 | vocabulary 80, knowledge 80, register 50, culture 50, legal basics 40 |
| AT-Instruct | 500 | vocabulary 108, daily life 62, cooking 53, geography 45, bureaucracy 40, transport 40, culture 40, health 40, education 36, nature and leisure 36 |
| classifier training data | 1,500 | AT 500, DE 500, CH 500 |

## Status and limitations

- The classifier was trained and tested on synthetic text built the same way, so the scores show that it learned the markers, not how it performs on real text. It has not been evaluated on real text.
- No language model has been scored on AT-Bench yet. The stated plan is a leaderboard, with the hypothesis that even large models score below 70%.
- A second version with 2,000+ instruction pairs is announced but not released.
- The scripts used to build the datasets and train the classifier are not part of the repositories, so the classifier cannot be retrained from what is published.
- The project is marked finished.

## Licence

The dataset and model cards on Hugging Face declare Apache 2.0, but the access gate asks for research-only use; this inconsistency is unresolved. The classifier is fine-tuned from the third-party model `bert-base-german-cased`, which has its own licence.

This description: Copyright © 2026 Serghei Brinza. All rights reserved.
