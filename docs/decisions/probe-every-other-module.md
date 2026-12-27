# probe-every-other-module

Status: current
Symbols: `submit_cycle`; `discover_modules`; `sources`; `fee_table`

## Choice

Each cycle discovers every loaded module, skips this module, and asks the rest for `sources` and then `fee_table`. It does not look up one module by the name `blvm-upstream`.

## Because

`submit_cycle` calls `discover_modules`, then for each module whose `module_name` is not `blvm-fees` it calls `sources`. A module that errors, times out, or returns a body that is not a JSON array is skipped. Each healthy row with an `id` is then asked `fee_table` with `{"source": id}`. `module.toml` requires `blvm.upstream.v1`, and the crate README says the module reads that API when it is loaded. The live lookup is the method names, not a pinned module id. Any loaded module that answers those two methods can contribute quotes.

A later agent that called only `blvm-upstream` would miss another module that implements the same methods. A later agent that required the API name on the discovery row would skip a module whose methods still work. Failed probes stay skips so one silent module does not abort the native submit.

## Rejected

Calling only the module named `blvm-upstream`. Filtering discovery by `blvm.upstream.v1` before the `sources` call. Aborting the cycle when one module fails `sources` or `fee_table`.

## Falsify

`submit_cycle` asks only one hardcoded module id or name for `sources` and `fee_table`, or a failed probe returns from the cycle instead of continuing.

## Anchors

`submit_cycle` in `src/main.rs`.
`requires_apis` in `module.toml`.
