# CrossTL translation matrix: Rust to Slang

Measured on commit [`1346448`](https://github.com/CrossGL/crosstl/commit/1346448d735f9fdb1fd6685191ccf444272d8359) at 2026-12-29T17:59:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Rust probe whose feature Slang has too straight to Slang, and slangc checked the result. The harness recorded compute probe verdicts (407 on vulkan-lavapipe). [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 484 supported, 0 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>2 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, it reads a clock or a ray query, which no second run repeats` (2): `read_clock_khr`, `read_clock_uvec2_khr`

</details>
