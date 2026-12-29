# CrossTL translation matrix: Metal to Slang

Measured on commit [`1346448`](https://github.com/CrossGL/crosstl/commit/1346448d735f9fdb1fd6685191ccf444272d8359) at 2026-12-29T17:59:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature Slang has too straight to Slang, and slangc checked the result. The compute probes of its language constructs also ran on a runtime (280 on vulkan-lavapipe), compared with Slang's own probes. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.8 %: 439 supported, 0 refused, 1 wrong, 0 untested.

## Gaps

<details>
<summary>1 gaps: 0 refused, 1 wrong</summary>

Wrong, by cause:

- `the translation loses Decoration.Patch`: `tessellation-patch-input`

</details>
