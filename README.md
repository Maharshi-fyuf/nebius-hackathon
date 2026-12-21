# SignalDesk AI — Design Proposal

**Status: design only.** This repository contains planning notes for an analyst-facing tool for reviewing security alerts. It does not contain a runnable backend, frontend, or benchmark. There is no live demo or measured performance to report.

The concept was scoped for the [Nebius × NVIDIA Global AI Hackathon](https://nebiusglobalaihackathon.devpost.com/), Apps & Agents track.

## Proposed workflow

1. Use a synthetic alert and related synthetic logs to draft a short investigation brief.
2. Require event IDs for each factual claim. A deterministic verifier would flag missing citations and distinguish evidence that exists from evidence that actually supports a claim.
3. Show the brief and its evidence to a human analyst for review. The proposed tool is read-only and does not take response actions.

The proposed stack is FastAPI, React/Vite, and SQLite, with NVIDIA Nemotron via Nebius Token Factory for draft generation. No model or provider integration has been verified. Any external inference or enrichment would require a separate data-handling review before using non-synthetic data.

## What would count as a working prototype?

- One runnable synthetic alert-to-brief example with a documented setup.
- Tests showing that the verifier accepts supported citations and flags missing or unrelated ones.
- A reproducible comparison of a rules-only baseline, a single model call, and the proposed workflow on the same labeled synthetic cases. Report the sample size, unsupported-claim rate, and evaluation limits.

Until then, treat all examples in the planning notes as illustrative, not as results.

See [design notes](docs/) for the work in this repository.
