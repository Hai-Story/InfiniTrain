# InfiniTrain T2-1 Validation Charts (`t2-1-assets`)

本孤儿分支托管 T2-1 中期/评审报告引用的 7 张 PNG 图表，避免向待合入 `master` 的代码主分支引入二进制文件。

- `01a_ablation_step_time_5090.png`：Llama-3.2-1B 四栏同步消融端到端步时降幅（2 × RTX 5090）
- `01b_ablation_peak_memory_5090.png`：Llama-3.2-1B 活跃显存峰值对比与 B80 无重算突破（2 × RTX 5090）
- `02a_nsys_layout_kernels.png`：Nsight Systems 广义布局核耗时与 Slice/Transpose 搬运核消除（10 步累计）
- `02b_nsys_dtod_bytes.png`：Nsight Systems 10 步累计 D2D 拷贝量对比（含 Pure View 对照）
- `03a_matrix_used_memory_delta.png`：统一训练矩阵 90 组有效配对活跃显存峰值变化分布
- `03b_matrix_pass_rate_overview.png`：四套统一训练矩阵吞吐、显存与精度检查达标率总览
- `04_gates_bisect_ctest_summary.png`：工程质量门禁、8 提交栈编译、Release CTest 与零拷贝验证看板

对应实测代码基线：`24506698c7baca446e11f63269b7d5a2f5d1c349`（tag `t2-1-benchmarked-2450669`，与 `418b65f` 及 `8336726` 非 `.md` 源码树一致）。
