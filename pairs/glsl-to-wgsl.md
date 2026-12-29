# CrossTL translation matrix: GLSL to WGSL

Measured on commit [`1346448`](https://github.com/CrossGL/crosstl/commit/1346448d735f9fdb1fd6685191ccf444272d8359) at 2026-12-29T17:59:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native GLSL probe whose feature WGSL has too straight to WGSL, and naga checked the result. The harness recorded compute probe verdicts (359 on vulkan-lavapipe, 1 on vulkan-lavapipe-to-webgpu-vulkan). [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.7 %: 376 supported, 1 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>1 gaps: 1 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support CrossGL resource type image2DMS yet; split texture/sampler/storage bindings are required`: `imageSamples`

</details>

<details>
<summary>3 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, the translation did not run (invalid)` (3): `sample-mask`, `sample-mask-input`, `specialization-array-size`

</details>
