# layacore

`layacore` will be the installable, hardened layer around Laya's typed decisions: a warm sidecar that loads the model once, a token-budget preflight, a persisted calibration store, and structured errors instead of Laya's bare `KeyError`s.

> **Status: work in progress.** This repository was created to claim the name. The implementation is under active development and nothing here is installable yet — there is no package to download and the API described below may still change.

## Planned

- **Warm sidecar** — keep the decision model resident in one long-lived process, so callers do not pay model-load time on every decision.
- **Token-budget preflight** — estimate the cost of a batch of decisions before spending it, and refuse or split the batch when the budget is short instead of failing halfway.
- **Persisted calibration store** — keep per-label reliability history on disk so probabilities remain comparable across runs rather than being recomputed from nothing each time.
- **Structured errors** — replace Laya's bare `KeyError`s with typed exceptions that name the offending label or level and list the valid choices.

## Not here yet

No published distribution, no stable API, no benchmarks, and no accuracy claims. This README will be rewritten when there is something real to describe.

## License

Apache-2.0. See [LICENSE](LICENSE).
