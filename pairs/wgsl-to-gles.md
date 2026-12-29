# CrossTL translation matrix: WGSL to GLSL ES

Measured on commit [`1346448`](https://github.com/CrossGL/crosstl/commit/1346448d735f9fdb1fd6685191ccf444272d8359) at 2026-12-29T17:59:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native WGSL probe whose feature GLSL ES has too straight to GLSL ES, and glslangValidator checked the result. The harness recorded compute probe verdicts (336 on vulkan-lavapipe, 8 on webgpu-vulkan-to-vulkan-lavapipe; 1 linked in opengles-llvmpipe). [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 366 supported, 0 refused, 0 wrong, 0 untested.

No gaps.
