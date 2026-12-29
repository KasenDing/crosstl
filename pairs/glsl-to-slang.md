# CrossTL translation matrix: GLSL to Slang

Measured on commit [`1346448`](https://github.com/CrossGL/crosstl/commit/1346448d735f9fdb1fd6685191ccf444272d8359) at 2026-12-29T17:59:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native GLSL probe whose feature Slang has too straight to Slang, and slangc checked the result. The harness recorded compute probe verdicts (410 on vulkan-lavapipe). [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 502 supported, 0 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>22 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its native probe did not run (driver-rejected)` (22): `subgroupPartitionNV`, `subgroupPartitionedAddNV`, `subgroupPartitionedAndNV`, `subgroupPartitionedExclusiveAddNV`, `subgroupPartitionedExclusiveAndNV`, `subgroupPartitionedExclusiveMaxNV`, `subgroupPartitionedExclusiveMinNV`, `subgroupPartitionedExclusiveMulNV`, `subgroupPartitionedExclusiveOrNV`, `subgroupPartitionedExclusiveXorNV`, `subgroupPartitionedInclusiveAddNV`, `subgroupPartitionedInclusiveAndNV`, `subgroupPartitionedInclusiveMaxNV`, `subgroupPartitionedInclusiveMinNV`, `subgroupPartitionedInclusiveMulNV`, `subgroupPartitionedInclusiveOrNV`, `subgroupPartitionedInclusiveXorNV`, `subgroupPartitionedMaxNV`, `subgroupPartitionedMinNV`, `subgroupPartitionedMulNV`, `subgroupPartitionedOrNV`, `subgroupPartitionedXorNV`

</details>
