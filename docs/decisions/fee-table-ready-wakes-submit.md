# fee-table-ready-wakes-submit

Status: current
Symbols: `FeeTableReady`; `submit_cycle`; `submit_interval_secs`

## Choice

A `FeeTableReady` event wakes `submit_cycle` immediately. The module does not wait out `submit_interval_secs` after the native table refreshes.

## Because

Setup registers `EventType::FeeTableReady` and spawns a loop that runs `submit_cycle`, then waits on either `trigger.notified()` or the submit interval. The event handler calls `notify_one` when the event is `FeeTableReady`. The interval remains the fallback when no native refresh arrives. Main's header says the module submits on each fresh native table.

A later agent that waited only on the interval would publish a blend table up to `submit_interval_secs` after the native quotes changed. A later agent that submitted only on `FeeTableReady` would miss an upstream change that did not refresh the native table. Both wakes stay.

## Rejected

Waiting only on `submit_interval_secs`. Submitting only on `FeeTableReady`. Ignoring `FeeTableReady` because the interval loop already runs.

## Falsify

`FeeTableReady` does not wake the submit loop, or the loop never runs `submit_cycle` except on that event.

## Anchors

The submit loop and the `FeeTableReady` handler in `src/main.rs`.
