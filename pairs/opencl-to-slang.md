# CrossTL translation matrix: OpenCL C to Slang

Measured on commit [`1346448`](https://github.com/CrossGL/crosstl/commit/1346448d735f9fdb1fd6685191ccf444272d8359) at 2026-12-29T17:59:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native OpenCL C probe whose feature Slang has too straight to Slang, and slangc checked the result. The compute probes of its language constructs also ran on a runtime (229 on vulkan-lavapipe), compared with Slang's own probes. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.7 %: 314 supported, 1 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>1 gaps: 1 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.opencl-printf-value-unsupported: OpenCLPrintfValueUnsupportedError: OpenCL C printf returns an int (N, or -N on failure), and CrossGL printf, the Vulkan debug print, returns nothing, so its result cannot be read [project.translate.opencl-printf-value-unsupported]`: `printf`

</details>
