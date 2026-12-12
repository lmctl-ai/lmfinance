# AGENTS.md

lmfinance is a static lmscript `_lmcode_` host embedding QuantLib: yield curves, bonds, swaps, options, Greeks, risk and calibration in one executable.

## Relationships

```repo-map
repo: lmctl-ai/lmfinance
depends_on: lmctl-ai/lmcode-cpp, lmctl-ai/lmplot
dependents: lmctl-ai/lmgallery, lmctlhq/interpreters
```


## Start here

Read `durable-memory/index.md` first (60-second takeover, document map, SDK pin), then only the chapters relevant to your task.

## Build and test

```sh
cmake -S . -B build
cmake --build build --parallel 4
./test.sh
```

`test.sh` needs the lmscript compiler. Third-party sources are fetched per `deps.lock` (`scripts/sync-deps.sh`); the vendored SDK is pinned by `sdk.lock` (`scripts/sync-sdk.sh --verify`).

## Rules for agents

- Do not hand-edit pinned SDK files under `cpp/` (`cpp/dslvm.hpp`, `cpp/stdlib/`); resync via `scripts/sync-sdk.sh`.
- Schema changes go through `scripts/gen-schema.py`; keep `test.sh` passing.
- Update the matching `durable-memory/` chapter with any behaviour change. Markdown only, no secrets, no emoji.
- Do not edit CI (`.github/workflows/ci.yml`) unless asked.
