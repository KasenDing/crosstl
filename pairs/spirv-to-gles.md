# CrossTL translation matrix: SPIR-V to GLSL ES

Measured on commit [`1346448`](https://github.com/CrossGL/crosstl/commit/1346448d735f9fdb1fd6685191ccf444272d8359) at 2026-12-29T17:59:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native SPIR-V probe whose feature GLSL ES has too straight to GLSL ES, and glslangValidator checked the result. The harness recorded compute probe verdicts (409 on vulkan-lavapipe; 3 linked in opengles-llvmpipe). [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 470 supported, 0 refused, 0 wrong, 4 untested.

## Gaps

<details>
<summary>4 untested: graphics 2, type 2</summary>

- `the target's own probe is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_NV_fragment_shader_interlock` (2): `rasterizer-ordered-buffer`, `rasterizer-ordered-image`
- `the target's own probe is rejected: ERROR: 0:10: '64-bit integer' : not supported with this profile: es`: `int64`
- `the target's own probe is rejected: ERROR: 0:10: '64-bit unsigned integer' : not supported with this profile: es`: `uint64`

</details>

<details>
<summary>1 supported compute probe a runtime did not run</summary>

- `on vulkan-lavapipe, its native probe did not run (driver-rejected)`: `OpGroupNonUniformPartitionEXT`

</details>
