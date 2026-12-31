# Changelog

## v1.0.0 (2026-12-31)

- Toolchain pinned to Blood `0.0.28` (root + desktop packages, CI workflows and release checksum).
- Domain completion: `matched_ids`, `match_count`, `total_items`, `matched_items`, `match_rate_pct`, `query_len`, `longest_excerpt`, `matched_excerpt_indices` added alongside the existing `ok`, `error`, `matches` fields.
- Validation: item limit 4096, non-empty query, query limit 1024 bytes (`query too long`), unique non-empty source IDs (`invalid or duplicate source`), excerpt limit 4096 bytes (`excerpt too long`), input text limit 1 MiB (`input too large`). Existing error strings preserved; error responses zero all counters.
- `workflow_tests.blood`: 20 tests covering matching order, no-match, empty items, empty/whitespace query, duplicate and empty IDs, 4096/4097 item boundaries, query and excerpt length boundaries, half-up `match_rate_pct` rounding, case sensitivity, byte lengths, error zeroing and determinism.
- Desktop app: header, description, editable input, Analyze / Load sample / Clear buttons, summary panel (matched IDs, matches, matched items, total items, match rate, status line); `LoadSample` message; 9 UI tests.
- Evaluation harness in `evals/`: 18 held-out cases, scorer helpers, native eval binary, Python runner, 4 scorer tests.
- Benchmarks: added `bench_scan` alongside `bench_workflow`; desktop keeps `bench_desktop_action`.
- Integration fixtures expanded to 15 exact-equality cases; docs (`README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `docs/ARCHITECTURE.md`), examples (`examples/valid.json`, `examples/invalid.json`) and `LICENSE`.
- CI runs check, lint, tests, native tests, integration, bench and evals; desktop CI checks kernel parity and runs UI tests.

## v0.1.0

- Initial experimental BloodResearch CLI: `Item`/`Request`/`Response` with `ok`, `error`, `matches`, `plan`, `process_json`, 3 workflow tests, desktop prototype and integration fixtures.
