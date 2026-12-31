# BloodResearch architecture

## Layers

1. **Domain (`workflow.blood`)** — pure, capability-free functions and records.
   - `Item { id: str, excerpt: str }`, `Request { query: str, items: Vec<Item> }`, `Response { ok, error, matches, matched_ids, match_count, total_items, matched_items, match_rate_pct, query_len, longest_excerpt, matched_excerpt_indices }`, all `@derive(std.Json)` so decode/encode are generated.
   - `plan(req: Request) -> Response`: validates limits in order (`item limit`, `empty query`, `query too long`), then scans items once, rejecting empty/duplicate IDs and over-long excerpts, tracking `longest_excerpt`, appending matching IDs and indices, and counting `matched_items`. `match_rate_pct` is rounded half-up with `(matched_items * 100 + n / 2) / n`, guarded by `n > 0`. Errors are built by `bad(message)` which zeroes every counter and clears every list.
   - `process_json(text) -> str fails { std.json.Bad }`: rejects text over 1 MiB with an encoded `bad("input too large")`, then decodes, plans and encodes.
   - Constants: `MAX_ITEMS = 4096`, `MAX_INPUT_BYTES = 1048576`, `MAX_QUERY_BYTES = 1024`, `MAX_EXCERPT_BYTES = 4096`.
   - Benchmarks: `bench_workflow` (JSON decode/plan/encode over a two-item fixture) and `bench_scan` (plan over 512 built items).
2. **CLI (`main.blood`)** — reads stdin bounded to `MAX_INPUT_BYTES + 1`, calls `process_json`, writes the JSON to stdout. Exit codes: `0` success (including `ok:false` validation results), `1` `std.sys.IoError`, `2` `std.Malformed` / `std.json.Bad`.
3. **Desktop (`desktop/`)** — separate Blood package depending on `ui` (with FFI allowance) and `bloodworks`.
   - `kernel.blood` is an exact namespace-renamed snapshot of the `workflow.blood` domain prefix (everything before `pub fn bench_workflow`), verified by the desktop CI workflow.
   - `main.blood`: `Msg { Edit(str), Analyze, LoadSample, Clear }`; `State` with `input` (defaults to `SAMPLE`), `status`, and five summary lines; `Summary` + `empty_summary()`; `analyze_summary(input)` returns a `Summary` (validation errors and `Invalid JSON` leave lines at their empty defaults); `analyze(input)` joins summary lines into one status string; `draw` renders header, description, field, Analyze / Load sample / Clear buttons and the summary panel; `on` handles the four messages. `bench_desktop_action` measures the reducer only.
   - `desktop_tests.blood` drives `ui.Scene` with `ui.FakeShell` and exercises initial state, edit, analyze happy path, malformed input, domain/cap errors, clear, load sample, error panel reset and empty items.
4. **Evals (`evals/`)** — `eval.blood` defines `EvalCase { id, input, expected }`, `EvalReport`, `score_bps`, `threshold_ok`, `responses_equal` (field-by-field including vector elements), `eval_main` and the `blood_research.eval_app.main` entry. `cases.json` holds 18 held-out raw-JSON cases. `run.py` builds the binary, runs it on the cases and asserts `pass_rate_bps >= 9000`. `eval_tests.blood` tests the scorer helpers.
5. **Fixtures (`tests/`)** — `cases.json` holds 15 input/expected pairs checked for exact JSON equality by `integration.py`, which also asserts exit code `2` for malformed inputs.

## Data flow

stdin JSON -> `std.json.decode<Request>` -> `plan` (validate + single scan) -> `Response` -> `std.json.encode` -> stdout. The desktop app performs the same flow in-process through `kernel.blood`, then renders the decoded `Response` fields as summary lines.

## Invariants

- Matching is literal, case-sensitive substring matching over supplied excerpts only; no network or file access in the domain.
- `matched_ids` always mirrors `matches`; `matched_excerpt_indices` is ascending and same length as `matches`.
- Error responses are `ok:false` with all counters zero and all lists empty.
- `desktop/kernel.blood` stays byte-identical to the namespace-renamed domain prefix of `workflow.blood`.
