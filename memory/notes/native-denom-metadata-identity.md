---
title: Native token metadata is identified by base denom
type: gotcha
scope: "scripts/init/entrypoint.sh"
confidence: 0.99
sources: [5]
updated: 2026-12-23
---
Genesis import identifies native token metadata by `.base == env.DEFAULT_DENOM`, not by its human-readable name.
`import_module_params` handles `bank_denoms_metadata` by querying `bank denoms-metadata` and assigning the matching records to `.app_state.bank.denom_metadata` (lines 153–156).
Both environment files set `DEFAULT_DENOM` to `uxion`; the same variable denominates genesis balances and validator gentxs.
PR #5 documents the upstream v37 name change from `xion` to `Verona`, which made name-based selection silently produce an empty metadata array.
When changing metadata import, preserve base-denom selection and check that a renamed record with the same base is retained.
