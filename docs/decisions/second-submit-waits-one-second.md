# second-submit-waits-one-second

Status: current
Symbols: `submit_cycle`; `submit_fee_table`; `blend-min`

## Choice

After `blend` is submitted, `submit_cycle` waits one second before it submits `blend-min`. The two tables are not sent back to back.

## Because

The node accepts one external fee table per module per second. A second `submit_fee_table` from the same module inside that second is rate limited and dropped. `submit_cycle` builds both tables and walks `blend` then `blend-min`. An empty quote list is skipped. When the loop index is greater than 0, the cycle sleeps one second before that submit.

A later agent that submitted both tables in one burst would lose `blend-min` to the rate limit. A later agent that submitted only `blend` would leave `blend-min` unregistered as a fresh table. The wait is what lets both estimators land.

## Rejected

Submitting `blend` and `blend-min` with no wait. Submitting only one of the two estimators. Retrying a rate-limited submit without waiting.

## Falsify

`submit_cycle` submits `blend-min` less than one second after a successful `blend` submit, or it never submits `blend-min`.

## Anchors

`submit_cycle` in `src/main.rs`.
