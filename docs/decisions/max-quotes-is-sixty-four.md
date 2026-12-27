# max-quotes-is-sixty-four

Status: current
Symbols: `MAX_QUOTES`; `targets_to_ask`; `get_fee_table`

## Choice

`targets_to_ask` keeps at most 64 targets. After sort and dedup it truncates the list to `MAX_QUOTES`.

## Because

The node rejects a native `get_fee_table` read with more than 64 targets, and it rejects an external submit with more than 64 quotes. `MAX_QUOTES` is 64, the same cap. `targets_to_ask` sorts and dedups first, then `truncate(MAX_QUOTES)`, so the kept targets are the 64 shortest unique values. `submit_cycle` asks native for that truncated list.

A later agent that dropped the truncate would ask native for every upstream target and fail the read when the union exceeded 64. A later agent that raised `MAX_QUOTES` above 64 would still fail at the node. The cap is the node's quote limit, not a blend preference.

## Rejected

Asking native for every unique upstream target with no cap. Setting `MAX_QUOTES` above 64. Truncating before sort, which would keep an arbitrary 64 rather than the shortest targets.

## Falsify

`targets_to_ask` returns more than 64 targets, or `MAX_QUOTES` is not 64.

## Anchors

`MAX_QUOTES` and `targets_to_ask` in `src/blend.rs`.
`submit_cycle` in `src/main.rs`.
