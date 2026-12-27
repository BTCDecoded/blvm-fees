# native-read-combined-conservative

Status: current
Symbols: `get_fee_table`; `submit_cycle`; `combined`; `conservative`

## Choice

Native quotes are read with view `combined` and mode `conservative`. The module does not read `history`, `mempool`, or `economical` for the merge.

## Because

`submit_cycle` calls `get_fee_table("combined", "conservative", &targets)`. The node accepts those two strings and rejects any other view or mode. Combined is history and mempool together. Conservative is the higher of the two fee modes. Those native quotes are the ones merged with upstream. The registered estimators still advertise both `conservative` and `economical` modes for the node's later selection.

A later agent that read `economical` would blend a lower native quote into both estimators. A later agent that read `mempool` or `history` alone would drop the other native source. The merge input is the combined conservative table.

## Rejected

Reading native `economical` quotes. Reading `mempool` or `history` alone. Asking a view or mode string the node rejects.

## Falsify

`submit_cycle` calls `get_fee_table` with a view other than `combined` or a mode other than `conservative`.

## Anchors

`submit_cycle` in `src/main.rs`.
