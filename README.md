# Tradiant

**An agentic trading OS for digital assets.** Tradiant gives trading agents the same market context from research and quantitative analysis through backtesting and approved execution. A user can describe a thesis in natural language, inspect the evidence and assumptions, and turn it into a strategy they can test.

We spent 10 months building Tradiant as a startup. We're now preparing a public release so independent researchers, quants, and developers can use and build on the work.

**Release status** · This repository publishes the plan. Source code, runnable examples, and dataset downloads are forthcoming.

## What we plan to release

1. **Research and backtesting quickstart.** A self-hosted workflow that turns a natural-language research question into an inspectable strategy and a reproducible backtest. It will include a small market-data sample, a pinned strategy revision, and explicit fee, funding, and missing-data assumptions.
2. **100+ TB of historical market data.** We plan to publish the dataset in batches, starting with the data needed to run the quickstart. Releases will document provenance, schemas, venue and date coverage, known gaps, dataset versions, and redistribution terms. The repository will link to downloads as batches become available.
3. **Copilot harness and evaluation tooling.** The planned release includes the agent harness, data schemas and connectors, and tooling to replay market data and evaluate research workflows. We'll publish benchmark configurations and scoring methods so contributors can measure changes in answer quality, latency, and inference cost.

## Benchmark

In our published CAIA-0927 self-evaluation, Tradiant Copilot passed **145 of 178 questions on the first attempt (81.5%)** using CAIA's released judge. In the same published comparison, GPT-6 Astra scored 69.1% without tools and 64.0% with native web search. CAIA measures crypto research performance. [Results and methodology](https://www.tradiant.ai/benchmark)

## Follow the release

Watch this repository for release updates. If you'd like to test an early release, open an issue and tell us which dataset, venue, or research workflow would be most useful to you.
