# GeoCritical Alpha

A causal–predictive research platform for modelling how consequential geopolitical events propagate through economically exposed markets, conditional on the receiving market's susceptibility state.

## Current scope

This repository is an early research scaffold. It implements the smallest reproducible slice:

1. load a timestamped geopolitical event;
2. map it to exposed and control markets;
3. calculate a pre-event Market Susceptibility Index;
4. create a simple counterfactual baseline;
5. record a versioned experiment.

It does **not** place live trades.

## Set-up

```bash
uv sync
uv run pytest
uv run geocritical-alpha demo
```

Open the notebooks through VS Code or:

```bash
uv run jupyter lab
```

## Project design

Read [`docs/high-level-spec.md`](docs/high-level-spec.md).

## Data policy

- `data/raw`, `data/curated` and `data/features` are ignored by Git except for placeholders.
- Never commit licensed market data, credentials or identifiable personal data.
- Every future experiment should record point-in-time data, code and configuration versions.

## Immediate milestone

**0.1 — Reproducible Event–Market Research Slice**

The first real dataset should use one carefully bounded geopolitical event class and a small set of preregistered exposed and control markets.
