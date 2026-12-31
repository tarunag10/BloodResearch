# BloodResearch

Status: **complete v1.0.0**. Native Blood JSON CLI and desktop app that find matching supplied source excerpts by literal text matching and return distinct source IDs in input order. It performs **no network fetching** and **no factual verification** — matching is purely literal and case-sensitive against the excerpts you supply.

Part of [BloodWorks](https://github.com/tarunag10/BloodWorks). Toolchain: Blood `0.0.28`.

## What it does

Given a JSON object `{ "query": str, "items": [{ "id": str, "excerpt": str }] }`, BloodResearch validates the request and reports:

- `ok`: whether validation succeeded
- `error`: validation error message, empty on success
- `matches`: distinct matching source IDs in input order (unchanged from v0.x)
- `matched_ids`: same list as `matches`
- `match_count`: number of distinct matching source IDs
- `total_items`: number of supplied items
- `matched_items`: number of matching item records (occurrences, not distinct IDs). Duplicate IDs are rejected, so this equals `match_count`.
- `match_rate_pct`: rounded (half-up) percentage `matched_items / total_items`; `0` when `total_items == 0`
- `query_len`: query length in UTF-8 bytes
- `longest_excerpt`: longest supplied excerpt in UTF-8 bytes (`0` when there are no items)
- `matched_excerpt_indices`: ascending indices into `items` of matching excerpts

Matching rule: `excerpt.contains(query)` (literal substring, case-sensitive, byte-oriented). No regex, fuzzy matching, tokenization or stemming.

On validation failure the response is `{ "ok": false, "error": "<reason>", ... }` with every counter zero and every list empty. Error strings are preserved from v0.x where they existed.

### Validation limits

| Rule | Error string |
| --- | --- |
| `items.len() <= 4096` | `item limit` |
| `query` non-empty after trimming whitespace | `empty query` |
| `query` at most 1024 bytes | `query too long` |
| each `id` non-empty after trimming whitespace and unique across items | `invalid or duplicate source` |
| each `excerpt` at most 4096 bytes | `excerpt too long` |
| input text at most 1 MiB (1048576 bytes) | `input too large` |

Duplicate source IDs are **rejected**, not counted twice. This keeps the existing `invalid or duplicate source` contract from v0.x.

## JSON contract

Input (stdin for the CLI):

```json
{"query":"Blood","items":[{"id":"a","excerpt":"Blood compiler"},{"id":"b","excerpt":"Rust"},{"id":"c","excerpt":"Native Blood tool"}]}
```

Output (stdout):

```json
{"ok":true,"error":"","matches":["a","c"],"matched_ids":["a","c"],"match_count":2,"total_items":3,"matched_items":2,"match_rate_pct":67,"query_len":5,"longest_excerpt":17,"matched_excerpt_indices":[0,2]}
```

Invalid example (`examples/invalid.json`, empty query):

```json
{"query":"","items":[{"id":"a","excerpt":"Blood compiler"}]}
```

Output:

```json
{"ok":false,"error":"empty query","matches":[],"matched_ids":[],"match_count":0,"total_items":0,"matched_items":0,"match_rate_pct":0,"query_len":0,"longest_excerpt":0,"matched_excerpt_indices":[]}
```

CLI exit codes: `0` for a well-formed request (including `ok:false` validation results), `1` for I/O errors, `2` for malformed JSON or non-UTF-8 input. Standard input is capped at 1 MiB; trailing input beyond the cap produces an `input too large` response.

## Commands

```sh
blood pkg lock
blood pkg fetch
blood check
blood lint
blood test
blood test --engine native
blood build blood_research.main -o app
python3 tests/integration.py
blood bench
python3 evals/run.py
```

## Desktop app

`desktop/` is a native Blood UI package (Blood `ui` host + the same domain kernel). It provides a header, a one-line description, an editable JSON input field, **Analyze**, **Load sample** and **Clear** buttons, and a summary panel showing matched IDs, matches count, matched items, total items, match rate percentage and a status line.

```sh
cd desktop
blood pkg lock
blood check
blood lint
blood test
blood test --engine native
blood build research_desktop.main -o desktop-app
blood bench
./desktop-app
```

Native host prerequisites: <https://github.com/anomalyco/blood/tree/v0.0.28/pkg/ui>. `desktop/kernel.blood` is a namespace-renamed snapshot of the `workflow.blood` domain prefix (everything before `pub fn bench_workflow`); CI verifies parity.

## Architecture

1. **Domain (`workflow.blood`)** — pure `@derive(std.Json)` records `Item`, `Request`, `Response`; `plan(Request) -> Response`, `process_json(text) -> str`, constants and two benchmarks (`bench_workflow`, `bench_scan`).
2. **CLI (`main.blood`)** — reads bounded stdin, calls `process_json`, writes JSON to stdout, maps errors to exit codes.
3. **Desktop (`desktop/`)** — `kernel.blood` mirrors the domain; `main.blood` holds `Msg`, `State`, `Summary`, `analyze_summary`, `analyze`, `draw`, `on`; `desktop_tests.blood` drives the UI scene and reducers.
4. **Evals (`evals/`)** — 18 held-out golden cases, a native eval binary with field-by-field response comparison and a 90% basis-point threshold, Python runner and scorer unit tests.
5. **Fixtures (`tests/`)** — 15 integration cases checked for exact JSON equality plus the malformed-input exit-code checks.

See `docs/ARCHITECTURE.md` for details.

## Benchmark scope

`bench_workflow` measures `process_json` on a two-item fixture; `bench_scan` measures `plan` over 512 supplied excerpts. `bench_desktop_action` measures the desktop analyze reducer only. None of these measure GPU rendering, process startup, or network behavior (there is no network behavior).

## Honest limitations

- Matching is literal substring matching only; case-sensitive, no fuzzy/regex/word-boundary modes.
- Only supplied excerpts are searched — BloodResearch never fetches sources and cannot verify factual claims.
- Duplicate source IDs are rejected, so `matched_items` never differs from `match_count` under valid input.
- Percentages are rounded half-up integers; `match_rate_pct` is item-record based, not character based.
- Length limits and `query_len`/`longest_excerpt` are byte counts, not Unicode scalar counts.
- The desktop app is an exploratory native prototype; its benchmark only measures the reducer, not rendering.
- Evaluation cases are held-out golden fixtures consistent with the documented contract, not independent ground truth.

## Blood fleet

Part of the [BloodWorks](https://github.com/tarunag10/BloodWorks) Blood fleet — hub README, [catalog](https://github.com/tarunag10/BloodWorks/blob/main/catalog.json) and the generated [verification ledger](https://github.com/tarunag10/BloodWorks/blob/main/docs/FLEET_VERIFICATION.md).

<details>
<summary>All 30 Blood repositories</summary>

- [BloodWorks](https://github.com/tarunag10/BloodWorks) — hub: catalog, ledger, shared packages
- [Blood-AI-Switchboard](https://github.com/tarunag10/Blood-AI-Switchboard)
- [BloodAPI](https://github.com/tarunag10/BloodAPI)
- [BloodAgentOS](https://github.com/tarunag10/BloodAgentOS)
- [BloodBenchmark](https://github.com/tarunag10/BloodBenchmark)
- [BloodBrowser](https://github.com/tarunag10/BloodBrowser)
- [BloodBuild](https://github.com/tarunag10/BloodBuild)
- [BloodCache](https://github.com/tarunag10/BloodCache)
- [BloodCode](https://github.com/tarunag10/BloodCode)
- [BloodContextForge](https://github.com/tarunag10/BloodContextForge)
- [BloodContract](https://github.com/tarunag10/BloodContract)
- [BloodDB](https://github.com/tarunag10/BloodDB)
- [BloodDeploy](https://github.com/tarunag10/BloodDeploy)
- [BloodDocument](https://github.com/tarunag10/BloodDocument)
- [BloodDrive](https://github.com/tarunag10/BloodDrive)
- [BloodEvidence](https://github.com/tarunag10/BloodEvidence)
- [BloodFlow](https://github.com/tarunag10/BloodFlow)
- [BloodGit](https://github.com/tarunag10/BloodGit)
- [BloodInference](https://github.com/tarunag10/BloodInference)
- [BloodLegalLint](https://github.com/tarunag10/BloodLegalLint)
- [BloodObserve](https://github.com/tarunag10/BloodObserve)
- [BloodQueue](https://github.com/tarunag10/BloodQueue)
- [BloodReason](https://github.com/tarunag10/BloodReason)
- [BloodRegulatory](https://github.com/tarunag10/BloodRegulatory)
- [BloodResearch](https://github.com/tarunag10/BloodResearch)
- [BloodStudio](https://github.com/tarunag10/BloodStudio)
- [BloodTerminal](https://github.com/tarunag10/BloodTerminal)
- [BloodTest](https://github.com/tarunag10/BloodTest)
- [BloodTransaction](https://github.com/tarunag10/BloodTransaction)
- [BloodVector](https://github.com/tarunag10/BloodVector)

</details>
