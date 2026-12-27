# submit-mode-none

Status: current
Symbols: `submit_cycle`; `ExternalFeeTableWire`; `mode`

## Choice

Each submitted table sets `mode` to `None`. The node then applies that table to both conservative and economical quotes.

## Because

`submit_cycle` reads native quotes as `combined` / `conservative`, then stamps `mode: None` on the `ExternalFeeTableWire`. The node maps a missing mode to `None` and maps `"conservative"` or `"economical"` to that fee mode. Combine uses `merge_applies`: `None` applies the external quotes in both fee-mode columns; `Some(mode)` applies them only in that column. The registered estimators advertise both modes. One integer merge is published once, and both node modes can use it.

A later agent that copied the native read and submitted `mode: "conservative"` would hide the blend table from economical `estimatesmartfee`. A later agent that submitted two tables, one per mode, would hit the one-table-per-second limit after `blend` and `blend-min`. The submit mode is unset so both node modes see the same quotes.

## Rejected

Submitting `mode: "conservative"` to match the native read. Submitting a second table with `mode: "economical"`. Submitting `mode: "economical"` only.

## Falsify

A submitted `blend` or `blend-min` table has `mode` other than `None`.

## Anchors

`submit_cycle` in `src/main.rs`.
`specs` in `src/main.rs`.
