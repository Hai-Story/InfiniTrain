# InfiniTrain T2-1 Validation Charts (`t2-1-assets`)

本孤儿分支托管 T2-1 PR 与评审报告引用的 12 张高清 PNG 图表（7 张 `2 × RTX 5090` 实测图 + 5 张 `单卡曦云 C550（64 GB） & 未改外部后端零拷贝闭环` 实测图），避免向待合入 `master` 的代码主分支引入二进制文件。

## 一、`2 × NVIDIA GeForce RTX 5090` 实测图表（基线 `9df8a0c` vs `2450669` / `5a59fea`）
- `01a_ablation_step_time_5090.png`：Llama-3.2-1B 四栏同步消融端到端步时降幅（2 × RTX 5090）
- `01b_ablation_peak_memory_5090.png`：Llama-3.2-1B 活跃显存峰值对比与 B80 无重算突破（2 × RTX 5090）
- `02a_nsys_layout_kernels.png`：Nsight Systems 广义布局核耗时与 Slice/Transpose 搬运核消除（10 步累计）
- `02b_nsys_dtod_bytes.png`：Nsight Systems 10 步累计 D2D 拷贝量对比（含 Pure View 对照）
- `03a_matrix_used_memory_delta.png`：统一训练矩阵 90 组有效配对活跃显存峰值变化分布
- `03b_matrix_pass_rate_overview.png`：四套统一训练矩阵吞吐、显存与精度检查达标率总览
- `04_gates_bisect_ctest_summary.png`：工程质量门禁、8 提交栈编译、Release CTest 与零拷贝验证看板

## 二、`单卡曦云 C550（64 GB）` 与未改外部后端零拷贝实测图表（基线 `9df8a0c`）
- `05a_ablation_step_time_c550.png`：Llama-3.2-1B 六场景三栏同步消融端到端步时降幅（单卡曦云 C550 · 64 GB，36 轮 ABBA 同步）
- `05b_ablation_peak_memory_c550.png`：Llama-3.2-1B 活跃显存峰值对比与 B80 实测 `35,793 → 29,355 MiB` 及 B256 无重算 `>64 GiB OOM → 51,016 MiB` 显存墙突破（单卡曦云 C550 · 64 GB）
- `06a_tracer_layout_kernels_c550.png`：10 步广义布局核发射消减（`5,132→485` / `8,012→645`）与 `Slice`/`Transpose` 搬运核归零（单卡曦云 C550 · 64 GB）
- `06b_tracer_dtod_bytes_c550.png`：10 步累计 D2D 拷贝量对比（单卡曦云 C550 · 64 GB，`Pure View` 全场景 `0 B`，`Full` 与 5090 `nsys` 逐字节一致）
- `07_maca_and_ctest_dashboard_c550.png`：未改官方 `InfiniTrain-Backends` 零拷贝闭环（`0 D2H` / `-91.7%` / `55/55` 单测）、单卡曦云 C550 实测与三端 CTest 看板
