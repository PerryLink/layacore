> **This repository is retired.**
>
> The Laya project now lives at **[laya-mcp](https://github.com/PerryLink/laya-mcp)**.
>
> This repository was a name reservation and is archived for URL stability. Do not use it for new work.

# layacore

`layacore` was the planned name for the installable, hardened layer around Laya's typed decisions: a warm sidecar that loads the model once, a token-budget preflight, a persisted calibration store, and structured errors instead of Laya's bare `KeyError`s.

> **Status: retired.** This repository was created to claim the name and never contained an implementation. The planned work moved to [laya-mcp](https://github.com/PerryLink/laya-mcp).

## Planned (never implemented)

- **Warm sidecar** — keep the decision model resident in one long-lived process, so callers do not pay model-load time on every decision.
- **Token-budget preflight** — estimate the cost of a batch of decisions before spending it, and refuse or split the batch when the budget is short instead of failing halfway.
- **Persisted calibration store** — keep per-label reliability history on disk so probabilities remain comparable across runs rather than being recomputed from nothing each time.
- **Structured errors** — replace Laya's bare `KeyError`s with typed exceptions that name the offending label or level and list the valid choices.

## Published packages

No functional package has been released. A name-reservation placeholder is published on npm:

- [`layacore@0.1.0`](https://www.npmjs.com/package/layacore) — a non-functional Node shim. It is not the planned implementation. Its npm README points to `pip install layacore`, but no `layacore` package is published on PyPI; the PyPI name is not reserved.

## Not here yet

No functional distribution, no stable API, no benchmarks, and no accuracy claims. Work on the actual project continues at [laya-mcp](https://github.com/PerryLink/laya-mcp).

## License

Apache-2.0. See [LICENSE](LICENSE).
