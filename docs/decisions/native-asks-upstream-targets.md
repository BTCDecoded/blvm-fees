# native-asks-upstream-targets

Status: current
Symbols: `targets_to_ask`; `NATIVE_TARGETS_WHEN_NO_UPSTREAM`; `submit_cycle`

## Choice

When any upstream table names a target, native is asked only those targets. The default LND target list is used only when the upstream target list is empty.

## Because

`submit_cycle` collects every target from healthy upstream quotes, then calls `targets_to_ask`. That function copies the upstream targets. Only if that list is empty does it extend `NATIVE_TARGETS_WHEN_NO_UPSTREAM`. It then sorts, dedups, and truncates. Native quotes therefore cover the same targets the upstream tables named. The test `a_stopped_upstream_submits_the_native_table_only` checks that an empty list still asks target 1, and that `[2, 9]` still asks 9.

A later agent that always unioned the LND list would ask native for targets no upstream source published. `blend` could then keep a native-only longer cheaper quote that the upstream tables never offered. A later agent that asked native for no targets when upstream was present would merge upstream quotes with an empty native table and skip the submit when native quotes were empty.

## Rejected

Always asking the LND default targets. Unioning LND targets with upstream targets. Asking native for an empty target list when upstream named targets.

## Falsify

`targets_to_ask` adds an LND default target when the upstream list is non-empty, or it returns an empty list when the upstream list is empty.

## Anchors

`targets_to_ask` and `NATIVE_TARGETS_WHEN_NO_UPSTREAM` in `src/blend.rs`.
`submit_cycle` in `src/main.rs`.
`a_stopped_upstream_submits_the_native_table_only` in `src/lib.rs`.
