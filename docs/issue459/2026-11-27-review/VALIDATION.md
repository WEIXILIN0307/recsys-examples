# DynamicEmb focused review evidence — 2026-11-27

Current upstream base: `42c90b9bf94f09af61adefaf2626f0ad634e457b`. Runs used one RTX PRO 6000 Blackwell (SM120), Python 3.12, PyTorch 2.13.0+cu130, FBGEMM 1.8.0+cu130 and TorchRec 1.8.0+0ea0ec0. The base extension and same-version eviction fatbins were built from current sources. The integration uses its own binary with the eight affected translation units recompiled.

| Scope | Tested head | Focused result |
|---|---|---|
| #559 pin ownership | `0da27dce9adf556bb24e151398866eb931c88b73` | 93 passed, 2 skipped |
| #560 adapter | `2eb1f0552af17aa15b0cc2ec6b93ee174bfba569` | 27 passed |
| #563 inclusive refusal | `3432b7b12eeb26f5b645083c9ba188517450cddc` | 7 passed |
| NINE refusal follow-up | `daa3fd51703c67fb67420d5b4d33f513e37c5eda` | 6 passed in the NINE/Storage-interface selection |
| HBM-only preview | `9589939512ba3cb4c85cb25e99914df839904d81` | 87 passed, 5 skipped including registered multi-rank cases; separate one-rank scored pipeline passed |
| #551 integration | `0d90406b8ace8d79c8a7e6ca2998e9effdf724ce` | 406 passed, 6 skipped |

The HBM-only preview compares against `983341eb99a3024cde86fc2babde0d1e15f0e0e8`, which stacks #559 and #560, not either cache fix. No native source is changed by the HBM preview.

## Why the remaining tests matter

- Adapter coverage is reduced from 310 executions to 27. Explicit cases span dense sequence, sum and mean, weighted sum, the upper pooled-width gate, unaligned views, fractional row strides, BF16/EC/EBC fallback, and output dtypes. Independent concurrency, invalid offsets, realignment, metadata stream ownership and overflow cases remain.
- #559 restores the upstream event handoff and removes three optimization-specific cases, an unused host-lock method, and a duplicate state field. It keeps real HBM/inclusive/NINE retained-backward, ordered cancellation, and rehash/erase regressions. Same retained-backward tests failed on the current base with 0 pins instead of 32.
- #563 keeps one case for each distinct SGD, Adam, FP16 state, and FP8 Adagrad state path, rather than doubling all four on pin ownership. Both zero-owner and older-owner cases remain, in addition to the existing three refusal tests. The current-base negative control previously failed all eight original combinations.
- In the HBM preview, the first unit is native HBM row-wise sequence training. Request-local receiver ownership and saturation recovery are tested; optional receiver type caching, pooled/processor, other storage backends, TW-RW and hierarchical receive/output changes are not in this diff. Both partial FP32 and complete BF16 refusal remain covered.
- Integration cases were reduced from 693 passed and 6 skipped at `c80ed09` to 406 passed and 6 skipped. Both counts were one-rank runs. The earlier two-GPU results were on different source, not a rerun.

## Commands

Run in the respective checkout under `corelib/dynamicemb`, with its extension and generated fatbins on the Python path. Use one visible GPU for the single-rank results.

```sh
t=test/unit_tests
python -m pytest -q "$t/test_dense_lookup.py"
python -m pytest -q "$t/test_pin_lease.py" "$t/test_no_grad_slot_lifetime.py" "$t/erase_async/test_async_erase.py" "$t/erase_async/test_erase_end_to_end.py" test/test_batched_dynamic_embedding_tables_v2.py::test_nine_cache_pins_follow_retained_and_abandoned_backward
python -m pytest -q "$t/test_cache_refused_insert.py" "$t/test_cache_refusal_recovery.py"
python -m pytest -q test/test_batched_dynamic_embedding_tables_v2.py -k 'test_nine_cache_partial_refusal or caching_ps_takes_the_evictions or caching_nine_ps'
torchrun --standalone --nproc_per_node=1 -m pytest -q "$t/test_hbm_receiver.py" "$t/test_hbm_row_state.py" "$t/test_dense_lookup.py" "$t/test_pin_lease.py"
torchrun --standalone --nproc_per_node=1 "$t/per_key_score/test_per_key_score_dist.py"
torchrun --standalone --nproc_per_node=1 -m pytest -q "$t/test_hbm_receiver.py" "$t/test_hbm_row_state.py" "$t/test_cache_receiver.py" "$t/test_storage_receiver.py" "$t/test_pooled_receiver.py" "$t/test_hier_receiver.py" "$t/test_storage_prefetch.py" "$t/test_storage_row_copy.py" "$t/test_fp8_snapshot.py" "$t/test_raw_lookup_dispatch.py" "$t/test_cache_refused_insert.py" "$t/test_cache_refusal_recovery.py" "$t/test_dense_lookup.py" "$t/test_pin_lease.py"
```

No current-head two-GPU, full NGC, real NVLink/GIN, deployed network PS, or throughput claims. [Prior performance data](https://github.com/WEIXILIN0307/recsys-examples/blob/ee3e312450572772d8b73285c7fba5026efd0186/docs/issue459/current-main-20261117/PERFORMANCE_REPORT.md) and the [historical two-GPU scope audit](https://github.com/WEIXILIN0307/recsys-examples/tree/638d1da825c520a1dacafb6d2caf0570ae971179/docs/issue459/claim-audit-20261118) retain their own commit IDs.
