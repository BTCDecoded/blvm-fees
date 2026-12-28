# blend-keeps-longer-and-cheaper

Status: current
Symbols: `merge_fee_estimates`; `plan`; `blend`

## Choice

`blend` keeps a quote only when the merged list is empty, or when that target is longer than every accepted target and that fee is cheaper than every accepted fee. It does not take the per-target minimum.

## Because

`plan` sorts fresh sources by `priority`, then `merge_fee_estimates` walks each source's quotes from short target to long. A zero fee is skipped. The first accepted quote seeds the list. A later quote is pushed only when `target` is greater than the highest accepted target and `fee` is less than the lowest accepted fee. The test `blend_min_is_the_per_target_minimum_then_a_prefix_min` shows `blend` as `[(1, 90), (3, 70)]` while `blend-min` also keeps target 6.

A later agent that took the cheapest fee at each target would turn `blend` into `blend-min` without the prefix pass. A later agent that kept every priority source's quote would publish a longer target at a higher fee than a shorter one. The longer-and-cheaper rule is the LN-Zap merge on integer sat/kvB.

## Rejected

Per-target minimum for `blend`. Keeping every quote from the first priority source. Accepting a longer target whose fee is not cheaper than every accepted fee.

## Falsify

`blend` contains a quote whose target is not longer than every earlier accepted target, or whose fee is not cheaper than every earlier accepted fee.

## Anchors

`merge_fee_estimates` and `plan` in `src/blend.rs`.
`blend_min_is_the_per_target_minimum_then_a_prefix_min` in `src/lib.rs`.
