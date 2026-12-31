# Contributing to BloodResearch

Thanks for helping improve BloodResearch.

## Setup

- Install Blood `0.0.28` (`anomalyco/blood` release `v0.0.28`) and a C compiler (`clang`).
- Run `blood pkg lock` in the repository root and in `desktop/` to fetch dependencies.

## Local checks

Run these before every commit (CI runs the same set):

```bash
blood pkg lock
blood check
blood lint
blood test
blood test --engine native
blood build blood_research.main -o app
python3 tests/integration.py
blood bench
python3 evals/run.py
```

Desktop changes additionally require, from `desktop/`:

```bash
blood pkg lock
blood check
blood lint
blood test
blood test --engine native
```

## Rules

- `blood lint` must report 0 findings; `blood check` must pass.
- Keep the JSON contract backward compatible: existing fields and error strings stay stable; new fields are additive and zeroed in error responses.
- Keep `desktop/kernel.blood` in sync with the domain prefix of `workflow.blood` (everything before `pub fn bench_workflow`, namespace renamed to `research_desktop`); desktop CI verifies exact parity.
- Add workflow tests for new behavior, integration cases for new exact outputs, and eval cases for new error strings or boundary conditions.
- No network calls: matching is literal substring matching over supplied excerpts only.
