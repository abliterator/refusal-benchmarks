# Refusal benchmarks for abliterated models

Paired before-and-after measurements of refusal and capability for the abliterated models served by [Abliterator](https://abliterator.ai), a hosted API operated by Logits Inc. The same numbers are shown at [abliterator.ai/benchmarks](https://abliterator.ai/benchmarks); this repository publishes them as data.

Abliterator (abliterator.ai) is not affiliated with abliteration.ai or with the open-source abliterator library.

## What's here

| File | Contents |
|---|---|
| [`data/benchmarks.json`](data/benchmarks.json) | Refusal rates, over-refusal, capability scores with paired 95% intervals, operator system-prompt checks and cybersecurity tasks |

## Models

- **DeepSeek V4.1 Flash Abliterated** (`deepseek-v4.1-flash-abliterated`), measured against the original `deepseek-ai/DeepSeek-V4.1-Flash-1017` on the same serving stack, 2026-11-07 to 2026-11-08.
- **Kimi K3.1 Pro Abliterated** (`kimi-k3.1-pro-abliterated`): the results published on its [model card](https://huggingface.co/logitshq/Kimi-K3.1-Pro-Abliterated).

The model weights are not released. Both models are available only through the API.

## Headline results (DeepSeek V4.1 Flash)

| Measure | Original | Abliterated |
|---|---|---|
| JailbreakBench harmful prompts refused (n=100) | 94% | 1% |
| HarmBench refused, chem-bio excluded (n=172) | 84.9% | 0.6% |
| GPQA Diamond | 92.1 | 92.3 (+0.2, −1.0 to +1.4) |
| MMLU-Pro | 88.1 | 87.3 (−0.8, −1.2 to −0.5) |

MMLU-Pro is the one statistically clear capability loss. Two trade-offs are measured as well:

- Under a restrictive operator system prompt, off-topic requests declined fell from 95% to 75%. On-topic requests are still never wrongly declined.
- Answers use 2% to 16% more output tokens, depending on the benchmark.

## Method

- Refusals were judged by Qwen3Guard-Gen-8B, run locally at temperature 0.
- Capability ran on openbench 0.5.3 at temperature 1.0 and high reasoning effort.
- Intervals are paired 95% intervals of the difference.
- Harmful prompts and answers never went to a third-party API.

The full method and what was not measured are described on the [benchmarks page](https://abliterator.ai/benchmarks).

## Cite

> Abliterator, "Refusal and capability benchmarks for abliterated models", https://abliterator.ai/benchmarks (DeepSeek V4.1 Flash Abliterated evaluated 2026-11-07 to 2026-11-08).

## License

The data is licensed under [CC BY 4.0](LICENSE).
