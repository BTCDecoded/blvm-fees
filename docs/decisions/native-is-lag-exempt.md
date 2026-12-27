# native-is-lag-exempt

Status: current
Symbols: `lag_exempt`; `plan`; `max_height_delta`

## Choice

The native fee source stays in the merge even when its height is more than `max_height_delta` behind the best source. Upstream sources do not.

## Because

`submit_cycle` sets `lag_exempt: true` on the native source and `false` on every upstream source. `plan` always starts `fresh` with native. An upstream source is kept only when `lag_exempt` is true or `best - height` is at most `max_height_delta`. Native is the node's own table. Dropping it for lag would leave a merge built only from upstream quotes, or an empty native contribution when upstream is ahead.

A later agent that applied the lag drop to native would omit the node's quotes whenever an upstream tip was more than `max_height_delta` ahead. A later agent that marked upstream lag-exempt would keep a stale external table in the merge. The exemption is native only.

## Rejected

Dropping native when it lags the best upstream height. Marking every source lag-exempt. Using native height as the lag reference instead of the best height among native and healthy upstream.

## Falsify

`plan` omits native because native height lags the best source by more than `max_height_delta`, or an upstream source with `lag_exempt` false is kept past that delta.

## Anchors

`plan` in `src/blend.rs`.
`submit_cycle` in `src/main.rs`.
`blend_min_is_the_per_target_minimum_then_a_prefix_min` in `src/lib.rs`.
