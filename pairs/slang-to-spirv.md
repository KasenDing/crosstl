# CrossTL translation matrix: Slang to SPIR-V

Measured on commit [`1346448`](https://github.com/CrossGL/crosstl/commit/1346448d735f9fdb1fd6685191ccf444272d8359) at 2026-12-29T17:59:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Slang probe whose feature SPIR-V has too straight to SPIR-V, and spirv-val checked the result. The harness recorded compute probe verdicts (417 on vulkan-lavapipe). [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 499 supported, 0 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>8 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through` (4): `unpackSnorm2x16ToHalf`, `unpackSnorm4x8ToHalf`, `unpackUnorm2x16ToHalf`, `unpackUnorm4x8ToHalf`
- `on vulkan-lavapipe, its native probe did not run (driver-rejected)` (3): `QuadAll`, `QuadAny`, `WaveMatch`
- `on vulkan-lavapipe, its native probe did not run (invalid)`: `InterlockedCompareExchangeFloatBitwise`

</details>
