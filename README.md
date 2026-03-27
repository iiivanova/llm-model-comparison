# LLM Model Comparison

A lightweight evaluation harness for comparing LLMs across quality, cost, and
latency - supporting both cloud (Claude Haiku, Claude Sonnet) and local models
(Llama 3.2, Mistral via Ollama).

## What it does

Runs a structured set of tasks across models and scores them using exact match,
substring match, and an LLM-as-judge approach (Claude Haiku as evaluator).
Produces cost-quality tradeoff visualizations to help pick the right model for
the job.

## Task categories

Classification, extraction, reasoning, summarization

## Setup

```bash
pip install anthropic openai pandas matplotlib seaborn
```

Set `ANTHROPIC_API_KEY` in your environment. For local models, install
[Ollama](https://ollama.com) and run `ollama pull llama3.2` and `ollama pull mistral`.
