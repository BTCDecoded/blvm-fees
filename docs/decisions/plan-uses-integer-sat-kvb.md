# plan-uses-integer-sat-kvb

Status: current
Symbols: `plan`; `merge_fee_estimates`; `blend_lnzap`

## Choice

Submit builds `blend` with integer `plan` / `merge_fee_estimates` on sat/kvB tables. It does not call `blend_lnzap`.

## Because

`submit_cycle` asks native and upstream for integer sat/kvB quotes, then `plan` merges those tables. `blend_lnzap` is the LN-Zap port: it takes sat/vB, applies `fee_multiplier` and `fee_minimum`, then converts with `toSatPerKvB`. Native and upstream tables are already sat/kvB. Running `blend_lnzap` on them would treat sat/kvB as sat/vB and scale the quotes again. The crate still exports `blend_lnzap` for the LN-Zap fixtures.

A later agent that routed submit through `blend_lnzap` would multiply already-converted rates. A later agent that deleted `blend_lnzap` would drop the fixture port, but submit would still be correct. The live submit path is the integer merge.

## Rejected

Calling `blend_lnzap` on native or upstream sat/kvB tables. Converting those tables back to sat/vB so the LN-Zap port can run. Applying `fee_multiplier` on the integer submit path.

## Falsify

`submit_cycle` calls `blend_lnzap`, or `plan` converts sat/kvB quotes as if they were sat/vB.

## Anchors

`plan` and `merge_fee_estimates` in `src/blend.rs`.
`blend_lnzap` in `src/lnzap.rs`.
`submit_cycle` in `src/main.rs`.
