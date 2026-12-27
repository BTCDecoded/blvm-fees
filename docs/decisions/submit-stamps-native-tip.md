# submit-stamps-native-tip

Status: current
Symbols: `submit_cycle`; `tip_hash`; `upstream_height`

## Choice

Each submitted table carries the native table's `tip_hash` and `tip_height`. It does not stamp an upstream source height or hash.

## Because

`get_fee_table` returns the node's current tip with the native quotes. `submit_cycle` copies that `tip_hash` and uses `native.tip_height` as `upstream_height`. The node rejects a table whose `tip_hash` is not the current tip, and it rejects a table whose `upstream_height` lags the node height by more than `max_lag_blocks`. An upstream source can be a few blocks behind and still be inside `max_height_delta` for the merge. Stamping that lagging height would fail the node's lag check even when the merge kept the source.

A later agent that stamped the best upstream height would drop submits whenever upstream lagged the node tip past `max_lag_blocks`. A later agent that stamped an upstream hash would fail the stale-tip check. The stamp is the native tip the quotes were read against.

## Rejected

Stamping the best upstream source height. Stamping an upstream block hash. Leaving `tip_hash` empty.

## Falsify

A submitted table's `tip_hash` is not the native table tip, or `upstream_height` is not the native tip height.

## Anchors

`submit_cycle` in `src/main.rs`.
