# Essential receiver tests

This follow-up changes tests only. It keeps current-main `42c90b9` and the same two verified native builds. Runs used a single RTX PRO 6000 Blackwell (SM120), PyTorch 2.13.0+cu130, FBGEMM 1.8.0+cu130 and TorchRec 1.8.0+0ea0ec0.

| Scope | Tested head | Result |
|---|---|---|
| #551 integration | `3c5c9f3aa7ac60b8be832876764e9b1eae1f422c` | 208 passed, 6 skipped (previously 406 passed, 6 skipped) |
| HBM-only feature tests | `ebeaa06f02d58e594b2191212a31b50028123d1e` | 37 passed, 3 skipped |
| HBM preview plus adapter and lifetime prerequisites | same HBM head | 79 passed, 5 skipped (previously 87 passed, 5 skipped) |

## Retention and consolidation

- Combined HBM and Cache receiver tests that had the same body and assertions for distribution, overlapping forward and backward. Explicit representative cases still exercise all three HBM, inclusive Cache, and Cache+PS paths. Cache-specific eviction still has its own test.
- Folded storage, pooled, and packed-row matrices across independent parameters. Retained distinct native and split-fused receive, scored input, empty input, admission and saturation refusal, mapping and shared output windows, cancellation, erase and finite-eviction recovery, dirty rows and optimizer bytes, and low-precision weighted and unweighted lookup.
- Kept real disabled-backend tests in the HBM preview, where Cache and Host are expected to remain raw. Removed the integration counterpart whose layouts were all enabled. Kept registered multi-rank tests unchanged.
- Routed both remaining cold checkpoint/RNG cases through explicit resolved EC/EBC lookup. Raw eval now uses the native gather, so the previous test did not instantiate the adapter it was intended to check. The test now confirms the adapter's module cache is cold before the call and populated afterward.

## Single-rank commands

Use each checkout's DynamicEmb build and generated fatbins. In `corelib/dynamicemb`:

```sh
t=test/unit_tests
# HBM-only feature tests
torchrun --standalone --nproc_per_node=1 -m pytest -q "$t/test_hbm_receiver.py" "$t/test_hbm_row_state.py"
# HBM preview with prerequisites
torchrun --standalone --nproc_per_node=1 -m pytest -q "$t/test_hbm_receiver.py" "$t/test_hbm_row_state.py" "$t/test_dense_lookup.py" "$t/test_pin_lease.py"
# #551 integration
torchrun --standalone --nproc_per_node=1 -m pytest -q "$t/test_hbm_receiver.py" "$t/test_hbm_row_state.py" "$t/test_cache_receiver.py" "$t/test_storage_receiver.py" "$t/test_pooled_receiver.py" "$t/test_hier_receiver.py" "$t/test_storage_prefetch.py" "$t/test_storage_row_copy.py" "$t/test_fp8_snapshot.py" "$t/test_raw_lookup_dispatch.py" "$t/test_cache_refused_insert.py" "$t/test_cache_refusal_recovery.py" "$t/test_dense_lookup.py" "$t/test_pin_lease.py"
```

Changed-file pre-commit and git diff checks passed. No dual-GPU, full NGC, NVLink/GIN, network PS or throughput run on these revisions. [Previous validation and scope](https://github.com/WEIXILIN0307/recsys-examples/blob/4dd61ff6c772cb6bf49b70150ca08eea1d80f5c1/docs/issue459/2026-11-27-review/VALIDATION.md).
