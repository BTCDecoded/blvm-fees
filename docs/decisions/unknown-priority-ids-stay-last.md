# unknown-priority-ids-stay-last

Status: current
Symbols: `priority_index`; `plan`; `priority`

## Choice

`priority` orders fresh sources. An id missing from that list is not dropped. It sorts after every listed id, then by the id string.

## Because

`plan` keeps native and every healthy upstream source that survived the lag drop, then `fresh.sort_by_key` uses `priority_index`. A listed id gets its index in `config.priority` and an empty tie string. An unlisted id gets `usize::MAX` and the id itself, so unlisted sources follow the listed ones and ties break alphabetically. Native stays in `fresh` even when `priority` omits `"native"`. The default list is `mempool-space`, `native`, `blockstream`. A new upstream id such as a custom feed still merges.

A later agent that treated `priority` as a whitelist would drop a healthy source the operator never named. A later agent that kept discovery order for unlisted ids would make the merge depend on `discover_modules` order. The list is the walk order for `merge_fee_estimates`, not a membership test.

## Rejected

Dropping sources whose ids are absent from `priority`. Keeping unlisted sources in discovery order. Putting unlisted sources ahead of listed ones.

## Falsify

`plan` omits a healthy, lag-fresh source because its id is missing from `priority`, or an unlisted id sorts before a listed id.

## Anchors

`priority_index` and `plan` in `src/blend.rs`.
`FeesConfig::default` in `src/config.rs`.
