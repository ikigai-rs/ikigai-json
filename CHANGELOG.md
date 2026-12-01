# Changelog

## 0.6.0

- ikigai-json moved to ikigai-core 0.5.7 (ledger #4608). Public APIs now use core 0.5 types.

## 0.5.1

- A program can no longer name the sandbox's internal definitions.

## 0.4.0

- Require ikigai-core 0.3.0, whose content store scopes held content to the
  deliverer's capability (ledger #2965). Public APIs now use core 0.3 types.
- Run the module conformance suite against ikigai-conformance 0.14.0.

## 0.3.2

- `json-from-csv` declares its `content` argument `reads_body`, since its body path
  streams it through `content_body`: since core 0.2.3 an undeclared reference
  argument is collected before the endpoint runs, so a large or streamed CSV failed
  `OverBudget` (ledger #2571). Requires ikigai-core 0.2.4, the release whose contracts
  publish `reads_body`. Conformance 0.12.0 (`BODIES`, `BODY-INPUTS`) runs in the tests.

## 0.3.1

- The jq sandbox's deadline reads the kernel's clock on every target, wasm included:
  the meter polls it at the existing 1024-fuel cadence, so a query past its time budget
  is refused on wasm too (ledger #2196). New `sandbox::run_with_clock`; a fixed or absent
  clock still leaves fuel enforcement in place.

## 0.3.0

- Add a one-shot NDJSON body for jq results on native targets, with backpressure,
  cancellation, per-value byte bounds, and terminal error items. jq still reads a
  bounded input document whole and retains its total output and sandbox bounds.
- Add incremental CSV-to-JSON bodies using csv-core, the reader underlying csv.
  Keep only the header, current row, and current input chunk. Preserve replayability
  when the input can be read again; unknown output length can prevent cache admission.
- Keep the existing `Endpoint::invoke` implementations and their bounds. `query()`
  and `from_csv()` now return `impl Endpoint` instead of concrete function endpoints.
- Require ikigai-core 0.2.1 and declare the failure classes propagated by body reads.
- On wasm, jq NDJSON remains a bounded collected one-shot body; CSV is incremental.
  Conformance 0.12.0 is not yet available on crates.io, so tests use 0.11.0 plus
  explicit body equivalence, early-stop, large-input, and budget checks.
