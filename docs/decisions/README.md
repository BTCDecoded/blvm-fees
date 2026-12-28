# Decisions

| Slug | Choice | Symbols |
|------|--------|---------|
| blend-keeps-longer-and-cheaper | `blend` keeps a quote only when it is a longer target and a cheaper fee | `merge_fee_estimates`; `plan`; `blend` |
| second-submit-waits-one-second | `blend-min` is submitted one second after `blend` | `submit_cycle`; `submit_fee_table` |
| native-is-lag-exempt | Native stays in the merge when it lags; upstream does not | `lag_exempt`; `plan`; `max_height_delta` |
| max-quotes-is-sixty-four | Native is asked at most 64 targets | `MAX_QUOTES`; `targets_to_ask`; `get_fee_table` |
| native-asks-upstream-targets | Native is asked upstream targets when any exist | `targets_to_ask`; `NATIVE_TARGETS_WHEN_NO_UPSTREAM` |
| fee-table-ready-wakes-submit | `FeeTableReady` wakes submit without waiting out the interval | `FeeTableReady`; `submit_cycle`; `submit_interval_secs` |
| plan-uses-integer-sat-kvb | Submit merges integer sat/kvB tables; it does not call `blend_lnzap` | `plan`; `merge_fee_estimates`; `blend_lnzap` |
| submit-stamps-native-tip | Submitted tables carry the native tip hash and height | `submit_cycle`; `tip_hash`; `upstream_height` |
| native-read-combined-conservative | Native quotes are `combined` / `conservative` | `get_fee_table`; `submit_cycle` |
| unknown-priority-ids-stay-last | Unlisted priority ids stay in the merge and sort last | `priority_index`; `plan`; `priority` |
| probe-every-other-module | Every other loaded module is asked for `sources` and `fee_table` | `submit_cycle`; `discover_modules`; `sources`; `fee_table` |
| submit-mode-none | Submitted tables set `mode` to `None` so both fee modes apply | `submit_cycle`; `ExternalFeeTableWire`; `mode` |
