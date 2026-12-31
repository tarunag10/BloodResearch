# BloodResearch native desktop app

Native Blood UI for BloodResearch. It searches supplied source excerpts by literal text matching and shows distinct matching source IDs in input order. No network fetching or factual verification.

## Layout

- Header and one-line description.
- Editable JSON input field (preloaded with the sample request).
- Buttons: **Analyze**, **Load sample**, **Clear**.
- Summary panel: matched IDs, matches count, matched items, total items, match rate percentage, and a status line.

`State` holds `input`, `status`, and the summary lines; `Summary` / `analyze_summary` compute them from `process_json`; `on` handles `Edit`, `Analyze`, `LoadSample` and `Clear`. `kernel.blood` is a parity-checked snapshot of the CLI domain prefix.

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

Native host prerequisites: https://github.com/anomalyco/blood/tree/v0.0.28/pkg/ui. This is an exploratory UI; its action benchmark measures the analyze reducer, not GPU rendering.
