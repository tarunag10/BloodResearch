# BloodResearch

Experimental native Blood CLI. Find matching supplied source excerpts and return distinct source IDs in input order, using literal text matching. No network fetching or factual verification.

Part of [BloodWorks](https://github.com/tarunag10/BloodWorks); consumes immutable core 0.1.1. Requires Blood 0.0.26 and Clang. This is not a completed desktop application.

```sh
blood pkg lock
blood pkg fetch
blood check
blood lint
blood test --engine native
blood build blood_research.main -o app
python3 tests/integration.py
blood bench
```

Send one JSON object on stdin; see tests/cases.json for examples. Input is capped at 1 MiB and at 4096 items. Malformed input exits 2; domain rejection returns ok=false. Benchmark measures the small supplied JSON fixture, not a full application.
