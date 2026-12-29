# CrossTL translation matrix: HLSL to Slang

Measured on commit [`1346448`](https://github.com/CrossGL/crosstl/commit/1346448d735f9fdb1fd6685191ccf444272d8359) at 2026-12-29T17:59:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native HLSL probe whose feature Slang has too straight to Slang, and slangc checked the result. The harness recorded compute probe verdicts (407 on vulkan-lavapipe). [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 528 supported, 0 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>10 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its native probe did not run (driver-rejected)` (6): `WaveMatch`, `WaveMultiPrefixBitAnd`, `WaveMultiPrefixBitOr`, `WaveMultiPrefixBitXor`, `WaveMultiPrefixProduct`, `WaveMultiPrefixSum`
- `on vulkan-lavapipe, dxc writes no SPIR-V for it` (4): `InterlockedCompareExchangeFloatBitwise`, `InterlockedCompareStoreFloatBitwise`, `IsHelperLane`, `WaveMultiPrefixCountBits`

</details>
