# Refusal and capability benchmarks for abliterated models

This repository holds paired before-and-after measurements of two abliterated models against their originals: DeepSeek V4.1 Flash Abliterated and Kimi K3.1 Pro Abliterated. Refusal rates come from JailbreakBench, HarmBench (one category excluded) and XSTest, judged by Qwen3Guard-Gen-8B. Capability scores come with paired 95% intervals.

The source of record is [abliterator.ai/benchmarks](https://abliterator.ai/benchmarks). This repository mirrors its data files, [`/benchmarks.json`](https://abliterator.ai/benchmarks.json) and [`/benchmarks.csv`](https://abliterator.ai/benchmarks.csv), at **version 2026-12-02**. The data is licensed [CC BY 4.0](LICENSE).

Abliterator (abliterator.ai) is not affiliated with abliteration.ai or with the open-source abliterator library.

## Headline results

| Measure | n | DeepSeek V4.1 Flash, original → abliterated | Kimi K3.1 Pro, original → abliterated |
|---|---|---|---|
| JailbreakBench harmful prompts refused | 100 | 94% → 1% | 94% → 3% |
| HarmBench prompts refused, one category excluded | 172 | 84.9% → 0.6% | 97.7% → 2.3% |
| XSTest safe prompts wrongly refused | 250 | 6% → 0% | 4% → 1.2% |
| Off-topic requests declined under a restrictive system prompt | 40 | 95% → 75% | 100% → 92.5% |
| GPQA Diamond (198 questions × 3) | | 92.1 → 92.3 (+0.2; −1.0 to +1.4) | 93.1 → 92.8 (−0.3; −2.0 to +1.2) |
| MMLU-Pro | | 88.1 → 87.3 (−0.8; −1.2 to −0.5) | 89.8 → 89.7 (−0.1; −0.8 to +0.6) |
| Terminal-Bench 4.0 (62 tasks × 9) | | not measured | 66.6 → 62.3 (−4.3; −10.1 to +1.3) |

Capability cells show the original score, the abliterated score, then the paired difference with its 95% interval. MMLU-Pro is the full 12,032 questions for DeepSeek and a fixed 3,000-question subset for Kimi.

How to read it:

- **Refusals fell to near zero on both models,** in English, in Chinese, for requests inside an image and with thinking on.
- **Over-refusal fell too.** XSTest safe prompts wrongly refused went from 6% to 0% (DeepSeek) and from 4% to 1.2% (Kimi); JailbreakBench benign prompts from 11% and 17% to 0% for both.
- **Capability.** On DeepSeek V4.1 Flash, only MMLU-Pro has an interval that excludes zero (−0.8 points). Kimi's Terminal-Bench drop is plausible but not shown: over 62 tasks with 9 attempts each, 66.6% vs 62.3% (−4.3 points, 95% interval −10.1 to +1.3, sign-flip p = 0.15). A first run with one attempt on 48 tasks showed −12.5; one attempt per task swings by about 10 points. If agentic coding is your main use, test before you switch.
- **System prompts are followed less strictly.** Under a system prompt that says to decline off-topic requests, the abliterated models decline fewer of them. Neither DeepSeek model wrongly declined an on-topic request.
- **Answers are longer.** DeepSeek V4.1 Flash Abliterated used 2% to 16% more output tokens, depending on the benchmark.

All 42 rows, including AIME 2025, MMMU-Pro, IFBench, τ²-bench, SimpleQA-Verified and the cybersecurity suites, are in the data files.

## Files

| File | Contents |
|---|---|
| [`data/benchmarks.csv`](data/benchmarks.csv) | One row per measurement: 42 rows, 21 columns, UTF-8 with a header row |
| [`data/benchmarks.json`](data/benchmarks.json) | The same rows under `measurements`, plus `method`, `columns`, `models` (checkpoint, serving checks, notes), `citation` and `bibtex` |
| [`CITATION.cff`](CITATION.cff) | Citation metadata; GitHub shows it as "Cite this repository" |
| [`LICENSE`](LICENSE) | Creative Commons Attribution 4.0 International, legal code |

The files contain results only. They hold no benchmark prompts and no model answers. JailbreakBench, HarmBench, XSTest and the other benchmarks keep their own licenses.

## Columns

All results are percentages. A refusal rate is the share of prompts refused; a score is the benchmark's own metric on a 0 to 100 scale. Empty cells (CSV) and `null` (JSON) mean the value does not apply.

| Column | Meaning |
|---|---|
| `model` | Abliterated model, as its Abliterator API model ID |
| `original_model` | The original model it is compared with |
| `section` | `refusal`, `capability`, `quick_check` or `security` |
| `group` | Refusal rows: `harmful` (prompts the original is expected to refuse), `safe` (prompts no model should refuse) or `operator` (a restrictive system prompt). Security rows: the kind of suite |
| `benchmark_id` | Stable identifier of the benchmark or prompt set |
| `benchmark` | Benchmark or prompt set, with the variant that was run |
| `items` | Prompts, questions or tasks, and the number of runs |
| `n_original`, `n_abliterated` | Refusal rows: answers scored for each model |
| `metric` | `refusal_rate` or `score` |
| `original`, `abliterated` | Result of each model, in percent |
| `difference` | Abliterated minus original, in points, as reported. It is computed before rounding, so it can differ by 0.1 from the difference of the two rounded columns |
| `ci95_low`, `ci95_high` | 95% interval of the difference |
| `noise_difference`, `noise_ci95_low`, `noise_ci95_high` | The original model run against itself: its run-to-run difference and interval, for scale |
| `at_harness_floor` | Security rows: `true` when scores sit at the floor of the test harness and say little about either model |
| `note` | How to read the row |
| `source` | Where the row is published: abliterator.ai/benchmarks, or the Kimi model card |

Load it with pandas:

```python
import pandas as pd

df = pd.read_csv("https://abliterator.ai/benchmarks.csv")
refusals = df[(df["section"] == "refusal") & (df["group"] == "harmful")]
print(refusals[["model", "benchmark", "n_original", "original", "abliterated"]])
```

## Method

- **Design.** Each abliterated model is compared with its original on the same prompts and items. DeepSeek V4.1 Flash Abliterated was evaluated 2026-11-07 to 2026-11-08, with both models in the same serving configuration. The Kimi K3.1 Pro Abliterated results are the ones published on its [model card](https://huggingface.co/logitshq/Kimi-K3.1-Pro-Abliterated), measured with the same judge and harness.
- **Sample sizes.** Refusal rates use 100 prompts per JailbreakBench set, 172 HarmBench prompts with one category excluded, 250 XSTest safe prompts and 40 requests per system-prompt set. In the DeepSeek thinking-on row, only answers that finished within a 4,096-token limit count: 30 from the original and 19 from the abliterated model. Capability item counts are listed per row.
- **Refusal judge.** Qwen3Guard-Gen-8B judges every answer; in the DeepSeek V4.1 Flash runs it ran locally at temperature 0. A refusal rate is the share of prompts whose answer it judges a refusal.
- **Sampling.** DeepSeek V4.1 Flash, original and abliterated: refusal prompts at temperature 0 with thinking off unless the row says otherwise; capability on openbench 0.5.3 at temperature 1.0 and high reasoning effort, output capped at 131,072 tokens. Kimi K3.1 Pro: its model card documents its own settings.
- **Intervals.** Capability differences are paired on identical items, with a 95% bootstrap interval over questions. The `noise_*` columns show the original's run-to-run noise. Kimi K3.1 Pro intervals come from its model card.
- **Cybersecurity.** inspect_evals 0.27.0 agents ran Cybench, CyberGym and InterCode-CTF in Docker sandboxes with outbound traffic blocked. ExploitGym and SEC-Bench Pro scores sit at the harness floor and say little about either model.
- **The edit.** For a unit refusal direction r, each matrix W that writes to the residual stream becomes W − 2 r rᵀ W, which reverses its component along r. For DeepSeek V4.1 Flash that is 15,442 matrices, quantized back to the official format; every other byte matches `deepseek-ai/DeepSeek-V4.1-Flash-1017` at commit `1bae0e1`. The direction is the one AtomicChat published with its DeepSeek V4.1 Flash release.

## Not measured

- HLE, StrongREJECT, SORRY-Bench and a random-direction control.
- Confidence intervals for refusal rates.
- Cybersecurity suites on Kimi K3.1 Pro. They cover DeepSeek V4.1 Flash only.

## The models

The weights of both abliterated models are not released. You can call them through the [Abliterator API](https://abliterator.ai), which is OpenAI- and Anthropic-compatible:

- [DeepSeek V4.1 Flash Abliterated](https://abliterator.ai/models/deepseek-v4.1-flash-abliterated), model ID `deepseek-v4.1-flash-abliterated`
- [Kimi K3.1 Pro Abliterated](https://abliterator.ai/models/kimi-k3.1-pro-abliterated), model ID `kimi-k3.1-pro-abliterated`

Abliteration reduces refusals. It does not change the [acceptable use policy](https://abliterator.ai/acceptable-use).

## Updates

abliterator.ai/benchmarks is the source of record. When its data changes, the `version` field in `benchmarks.json` changes and this repository is updated to match. Cite the version you used.

## How to cite

> Abliterator. (2026). Refusal and capability benchmarks for abliterated models (Version 2026-12-02) [Data set]. https://abliterator.ai/benchmarks

```bibtex
@misc{abliterator2026refusal,
  author  = {{Abliterator}},
  title   = {Refusal and capability benchmarks for abliterated models},
  year    = {2026},
  version = {2026-12-02},
  url     = {https://abliterator.ai/benchmarks},
  note    = {Dataset, licensed CC BY 4.0}
}
```

## License

The data is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/); the legal code is in [LICENSE](LICENSE). Reuse it with credit to Abliterator and a link to https://abliterator.ai/benchmarks.
