# LoRA Fine-Tuning a Small LLM for Text-to-SQL

Fine-tuned **Qwen2.5-0.5B-Instruct** with **LoRA** to turn plain-English questions into SQLite queries, and measured the gain against the base model on held-out questions. Trained on a free Google Colab GPU in under 2 minutes.

## Results

Evaluated on **300 held-out questions** that were never used in training.

| Model | Exact match | Valid SQL |
| --- | --- | --- |
| Qwen2.5-0.5B-Instruct (base) | 39.0% | 93.3% |
| + LoRA fine-tune (r = 16) | **67.7%** | **97.0%** |

- **Exact match:** the generated query equals the gold query after normalising case, whitespace and quotes.
- **Valid SQL:** the query runs without error against the question's schema in SQLite, which catches syntax errors and wrong column names.

Fine-tuning raised exact match by **28.7 percentage points** while training only 1.75% of the model's parameters.

It fixed **97** questions the base model got wrong and broke **11** it had right, a net gain of 86 (117 → 203 correct).

## Setup

| Item | Value |
| --- | --- |
| Base model | Qwen/Qwen2.5-0.5B-Instruct |
| Dataset | b-mc2/sql-create-context (3,000 train / 300 test, disjoint) |
| Method | LoRA on all attention and MLP projections, r = 16, alpha = 32, dropout 0.05 |
| Trainable parameters | 8,798,208 (1.75% of the model) |
| Training | 1 epoch, learning rate 2e-4, cosine schedule, fp16 |
| Hardware and time | Free Google Colab GPU, 1.8 minutes of training |
| Loss | computed on the SQL answer only, not on the prompt; final average training loss 0.080 |

## What I learned

Fine-tuning fixed **97** questions the base model got wrong and broke **11** it had right (117 → 203 correct out of 300).

From a sample of 10 remaining failures:

| Error type | Count | Example |
| --- | --- | --- |
| Quotes around a number only | 2 | `losses = "6"` vs gold `losses = 6` |
| Gold label questionable | 1 | "Which Pick #…?" labelled with `COUNT(pick__number)` |
| Value written differently | 2 | `round = "6"` vs gold `"round 6"` |
| Wrong aggregate | 4 | `AVG` instead of `SUM`; `COUNT(year)` for "What year…" |
| Conditions mixed up | 1 | `draws < 29` instead of `draws > 3` |

- **Exact match understates quality:** 3 of the 10 sampled "errors" are equivalent to, or better than, the gold answer.
- **Fine-tuning mainly taught the dataset's conventions:** lowercase values, double quotes and copying values exactly. The base model capitalised and shortened values (`'Central Crossing'`, `'cosworth'`).
- **The remaining real errors are reasoning errors:** choosing the right aggregate and binding each number to the right column. Next steps: a larger base model (1.5B), more training data, or execution-based scoring on populated tables.

## Run it

Open `lora_text2sql_finetune.ipynb` in Google Colab, set the runtime to a T4 GPU, and run all cells. The adapter is saved to `lora-text2sql/`.
