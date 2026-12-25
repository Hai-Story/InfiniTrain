# InfiniTrain 逐项验收与结论

**运行环境为 2 × NVIDIA GeForce RTX 5090（各 `32,607 MiB`，驱动 `595.71.05`，CC `12.0`，CUDA `13.2`，NCCL `2.27.3`，GCC/G++ `13.4.0`）。** 使用同一套训练数据与权重，对比上游基线 `9df8a0c` 与最终交付分支 `2026-fall-Hai-Story-T2-1`（当前 `HEAD=8336726330ba87390742020bb0faa4e6dfcad0a4`：前 7 个提交 `418b65f` 为 0 文档纯代码+测试，末提交 `8336726` 仅含合规附件 `HONOR_CODE.md` 与 `REFERENCE.md`；非 `.md` 树与实测锚点 `2450669` 逐字节一致，`218 files changed, +33,710 / -7,365`）。以下全部实测数据以 **`2450669`**（tag `t2-1-benchmarked-2450669`）为唯一候选实现基线：正式 CTest、统一 runner、`timing/`、`nsys/` 与 `gpt2-bf16-repeat/` 直接运行交付二进制；`synchronized/` 与 `diagnostic/resume-study/` 使用已归档的轻量计时/检查点插桩补丁（`*.diff`）。

[逐组结果与每步 Loss](RESULTS.md) · [单基线证据索引与校验和](evidence/validation-20261221/README.md)

## 主要结论

- **工程门禁、`git bisect` 与三套构建 CTest（`2450669`，全部 0 失败）**　6/6 项静态门禁全通过且均含显式 `*_rc=0`：[lint/](evidence/validation-20261221/lint/)（`git diff --check`、`black` 11/11、`clang-format-16 --all --check`、`clang-tidy-18` + `InfiniTrainTidy.so` 覆盖 **235 个 CPU TU** 与 **33 个 CUDA TU** 0 诊断、官方 `scripts/iwyu.py --all` `USE_OMP:BOOL=OFF` 覆盖 **210/210 TU**）。[bisect/summary.csv](evidence/validation-20261221/bisect/summary.csv) 验证 **9/9 个提交逐个 `host + cuda` 独立编译通过（Commit 1–6 `BUILD_TEST=OFF`，Commit 7–9 `BUILD_TEST=ON`，全部 `host_rc=0, cuda_rc=0`）**。三套独立 Release 构建全量 CTest 零失败：`host` **587 passed / 57 skipped / 0 failed（644 total，3.78 s）**、`cuda` **628 passed / 57 skipped / 0 failed（685 total，90.14 s）**、`cuda-prof` **630 passed / 57 skipped / 0 failed（687 total，90.58 s）**（[gtest-cases.log](evidence/validation-20261221/tests/gtest-cases.log)），含 **`OfficialMacaBackendSignaturesMatchCoreDispatch`（103 项官方 MACA 核签名镜像静态校验）** 与 6 组双卡集合通信/视图测试。
- **官方 runner 与四栏同步消融（纯 View/Stride 独立达标）**
  - **官方未改 runner 步时**（[support/pairs.csv](evidence/validation-20261221/audit/support/pairs.csv)）：`llama3_b40_bfloat16` **`-17.91%`**、`llama3_b80_uniform2_bfloat16` **`-23.86%`**（均大幅超越赛题 8%–12% 参考线）。
  - **4 栏同步消融**（[ablation/summary_4col.csv](evidence/validation-20261221/ablation/summary_4col.csv)）：关闭紧凑 CE、`SwiGLUBackwardInPlace`、`EmbeddingBackwardAccumulate`、融合 `RMSNorm` 与默认内存池调整后，**纯 View/Stride 主路径（`INFINITRAIN_PURE_LAYOUT_ABLATION=1`）在单卡与 TP 主场景仍保留 85.5%–96.6% 的完整步时收益**：`b40` **`-22.73%`** vs 完整版 `-25.29%`（保留 **89.9%**）、`b80u` **`-23.76%`** vs `-27.42%`（保留 **86.7%**）、`tp2sp` **`-7.06%`** vs `-7.30%`（保留 **96.6%**）、`b4_fp32` **`-10.41%`** vs `-11.77%`（保留 **88.5%**）、`b4_lora_fp32` **`-16.62%`** vs `-19.43%`（保留 **85.5%**）；通信受限 `cp2` 为 `-0.97%` vs `-1.24%`（保留 **78.7%**）。默认 `512 MiB` 内存池阈值相对 `MEMPOOL=0` 在主单卡/TP 场景步时差异 `<0.09%`（`cp2` `-0.43%`）。*(注：另一次独立 2 轮显式同步复测 [synchronized/comparison.csv](evidence/validation-20261221/synchronized/comparison.csv) 为 `b40 -25.25%`、`b80u -27.53%`、`tp2sp -7.31%`、`cp2 -0.83%`；`b80` 无重算 32 步稳态中位 **`280.53 ms/步`**、`18,251 tok/s`、峰值 `29,355 / 30,368 MiB`。)*
  - **`nsys` 轨迹**（[diagnostic/nsys/deltas.csv](evidence/validation-20261221/diagnostic/nsys/deltas.csv)）：五场景 `narrow`（`Slice`/`Transpose`）搬运核全部 **`-100%`（降至 `0`）**，广义 `layout` 核数在单卡 `b40`/`b80u` 下降 **`90.55%` / `91.95%`**、`layout_ms` 耗时降 **`-90.74% ~ -97.78%`**，`tp2sp` `dtod` **`3,900 → 0`（`98.91 GB → 0`）**；`b40`/`b80u` 的 **`pure_view`** 模式 `dtod = 0`，而完整版 `dtod: 0 → 10`（`6.57 GB` / `13.13 GB`）系 `CompactAutocastCE` 每步 1 次 BF16 logits 快照（替代上游 2 倍体积 FP32 `Cast`）。
- **零拷贝 v2 与微基准（`2450669`）**　28/28 别名操作 `28,000` 次全零，6/6 正对照 `60` 次核 / `92,160 B`（[zero-copy/trace.csv](evidence/validation-20261221/zero-copy/trace.csv)）；`stride_benchmark` CLI 7/7 OK；3 轮 **真实训练尺寸 [micro/shapes/summary.csv](evidence/validation-20261221/micro/shapes/summary.csv)**：**`43/64`** 更快（中位 `-17.40%`），其中 **Llama-3 训练尺寸 `29/32` 更快（FP32 `16/16` 全胜，BF16 `13/16` 更快，融合 `rmsnorm` `-77.36%`）**；3 轮核心小张量微基准 [micro/summary.csv](evidence/validation-20261221/micro/summary.csv)：CPU **`23/23`**（中位 `-85.36%`）、CUDA **`13/23`**（中位 `-10.81%`）、BF16 **`12/23`**（中位 `-1.40%`）更快。
- **四套统一训练矩阵（`2450669`，`manifests/runs.csv` 归档 369 份文件）**　候选训练 **`184/186`** 完成（主矩阵 `154/156` vs 基线 `150/156`，仅 `llama3_2` FP32 B80 双模式 OOM；全部 `missing_profiles=0`）。`compare_tps.py` 全四套 **`90/90` 有效普通配对全部通过默认 20% 门限**（**`67/90` 吞吐提升**，最差小模型 `gpt2_2_lora` `-2.99%` TPS / `+3.27%` 步时）；**`UsedMemHigh` 双模式 `180/180`（`90/90` 普通 + `90/90` Profile）全部严格下降（中位 `-420.5 MiB`）**；Profile 模式 `ReservedMemHigh` **`0/90` 上升（中位 `-384 MiB`）**，普通模式 **`8/90` 组**因默认 `512 MiB` 池阈值略升（`+32 ~ +896 MiB`）。官方 `compare_loss.py`（非 Profile）与 Profile 逐步补充统计：**官方原参单/双卡 FP32 `16/16` 双模式 100% 零越界通过**；`support` **`3/3`（普通 & Profile）**、`megatron` **`6/6`（普通 & Profile，0 越界）**、`matrix` **`69/75` 普通（`fp32: 31/32`、`bfloat16: 38/43`）& `68/75` Profile**、`fixture`（非官方合成随机权重）`3/6` 普通 & `2/6` Profile。`resume.csv` 320 步点中交付版 GPT-2 普通 BF16 / Profile FP32 & BF16 均为 **`0.000000`**（上游基线 GPT-2 Profile BF16 自漂达 `0.019652`）；独立受控诊断 [resume-study/summary.csv](evidence/validation-20261221/diagnostic/resume-study/summary.csv) 严格针对 **GPT-2 124M**（`src` BF16 `0.0`，FP32 `1.0e-6`）。

## 7. 基础验收标准

| 条目 | 验收项 | 本机结论 | 证据与边界 |
| --- | --- | --- | --- |
| 7.1 | 指定配置与统一脚本 | 双卡范围完成（`34/220` 原参） | 覆盖全部 34 组 1/2 卡原参（主矩阵 28 + Megatron 6）与 50 组适配，统一未改动 `run_models_and_profile.bash`（`missing_profiles=0`）。[上游目录](evidence/validation-20261221/audit/matrix/upstream.csv) · [逐组结果](RESULTS.md) |
| 7.2 | Storage、Sizes、Strides、Offset、连续性 | 通过 | 复用 `TensorBuffer` 解耦布局元数据、4 类强类型偏移、连续限定 `ForkVersionDomain`、`SetData(..., preserve_data=true)` 版本递增、`TensorAccess::VersionCounter` 轻量原子版本跟踪、空视图尾部步长偏移与显式 `Contiguous()`。 |
| 7.3 | 基础 View 与 Copy 边界 | 通过 | 覆盖 `Slice`/`Narrow`/`Transpose`/`Permute`/`View`/`Reshape`/`Expand`/`Chunk`/`Split`/`Flatten`/`Squeeze`/`Unsqueeze`；`StagesHostCopy` 清错与连续 D2H 流同步。 |
| 7.4 | 核心算子非连续输入与 PyTorch 对照 | 指定场景通过 | 覆盖 Unary/Binary/Cast/Fill/Concat/Linear（FP32/BF16/FP16）/Matmul/BMM/LayerNorm/RMSNorm/Softmax/Embedding（FP64 累加）/通信核；`gemm.h` 完整保留上游 `GemmParams::{A, B, C}` ABI；14 个 `.cu` 41 处参数修饰符统一封装为 `INFINITRAIN_GRID_CONSTANT`。 |
| 7.5 | 前反向、广播、别名和更新 | 通过 | 按输出槽 `MarkOutputRebound`、`HookHandleImpl` 弱引用、`ResetAccumulator(this)` 身份校验、`retained_leaves_` 自返回摘除、`BackwardPartial` 四阶段生命周期注释与嵌套反向隔离、`in_engine_backward_call_` RAII 与 unpack hook 全量复查。限于一阶求导。 |
| 7.6 | Feedback、诊断和回退 | 通过 | `DtypeCapabilities`/`MutatedArgs`/`ContiguousArgs`/`CrossDeviceCapabilities`、多进程 `.rank<R>.pid<P>` `StrideFeedback`、独立纯布局消融开关 `INFINITRAIN_PURE_LAYOUT_ABLATION=1`；设计层零修改兼容官方 `InfiniTrain-Backends`（103 项签名镜像静态校验 + Fake 后端 L0/L1/L2 契约单测，实机待补测）。 |
| 7.7 | 统一执行、Loss 和稳定性 | 执行完成，数值透明呈现 | `compare_tps.py` **`90/90` 有效普通配对通过默认门限**（`67/90` 提升，最差 `-2.99%`）；官方原参 FP32 **`16/16` 双模式 100% 通过**；`support` `3/3`、`megatron` **`6/6`（普通 & Profile 全绿）**、`matrix` `69/75` 普通 & `68/75` Profile、`fixture`（非官方随机权重）`3/6` 普通 & `2/6` Profile。 |
| 7.8 | Slice、Transpose 搬运核减少 ≥90% | 实测达标 | `nsys` 五场景 `narrow` **`-100%`（降至 `0`）**；广义 `layout` 核数 `b40 -90.55%`、`b80u -91.95%`，`layout_ms` 降幅 `-90.74% ~ -97.78%`；`tp2sp` `dtod` `3,900 → 0`（`98.91 GB → 0`）；`b40`/`b80u` `pure_view` 下 `dtod = 0`。 |
| 7.9 | 零拷贝 View 不额外搬运 | 通过 | 零拷贝 v2（[trace.csv](evidence/validation-20261221/zero-copy/trace.csv)）：28/28 别名操作 `28,000` 次全零；6/6 正对照 `60` 次核 / `92,160 B`。 |
| 7.10 | 核心算子无明显退化 | 训练尺寸 43/64（Llama 29/32）更快 | 训练尺寸 **`43/64`** 更快（中位 `-17.40%`，Llama-3 FP32 **`16/16`**、BF16 **`13/16`**，`rmsnorm -77.36%`）；小张量核心微基准 CPU **`23/23`**、CUDA **`13/23`**、BF16 **`12/23`** 更快（连续路径含亚微秒级主机校验常数；纯 BF16 小形状 `rmsnorm` 未开 Autocast `+4.02 μs`）。 |
| 7.11 | 显存峰值不高于基线 | 活跃峰值 180/180 全降 | `UsedMemHigh` 全四套双模式 **`180/180` 全部严格下降（中位 `-420.5 MiB`）**；Profile 模式 `ReservedMemHigh` **`0/90` 上升（中位 `-384 MiB`）**；普通模式 `8/90` 组因默认 `512 MiB` 池阈值略升（设 `MEMPOOL=0` 消除）。 |

## 8. 加分项

| 条目 | 验收项 | 本机结论 | 证据与边界 |
| --- | --- | --- | --- |
| 8.1 | 更多算子与复杂布局 | 已实现 | `Squeeze`/`Unsqueeze`/`Flatten`、非末轴规约、Softmax、Embedding FP64 累加、非连续优化器、3D 批量直算 Linear、CUDA FP16 Linear、RMSNorm 无损 ND 视图与设备无关通信核。 |
| 8.2 | 扩大零拷贝与减少发射 | 已验证 | `tp2sp` `dtod` **`98.91 GB → 0`**；`sb-cuda-fp32-{final,force}.csv` 验证强制物化触发 9 项拷贝（`16 KB–786 KB`），直算路径除复合场景（`4 KB`）外全为 `0 B`。 |
| 8.3 | Feedback 与后端扩展性 | 已实现 | 完整保留 `GemmParams::{A, B, C}` ABI（`InfiniTrain` 与 `InfiniTrain-Backends` 均 MIT）；103 项官方 MACA 签名镜像静态校验；41 处 `INFINITRAIN_GRID_CONSTANT`；`CUDA` 内存池释放阈值可配且非致命降级。 |
| 8.4 | 测试广度与可 bisect 提交栈 | 已覆盖 | 3 套 Release CTest **`587 / 628 / 630 passed`（各 57 skipped，0 failed）**；6/6 静态门禁全 `*_rc=0`；**9/9 提交独立 `host + cuda` 编译全绿**（Commit 1–6 `BUILD_TEST=OFF`，7–9 `BUILD_TEST=ON`）。 |
| 8.5 | PyTorch 语义分析报告 | 已完成 | 独立提交的技术报告第二部分系统总结已对齐（含拒绝 `step <= 0` 的 `Slice`）、显式保护与未实现边界。 |
| 8.6 | Llama BF16 步时改善 8%–12% | 单卡超额达成（纯 View 单独达标） | 官方 runner：`b40 -17.91%`、`b80u -23.86%`；四栏同步消融纯 View/Stride 单独达成 `b40 -22.73%`、`b80u -23.76%`（完整版 `-25.29%` / `-27.42%`、`tp2sp -7.30%`、`cp2 -1.24%`）；`b80` 稳态 `280.53 ms/步`。 |
| 8.7 | 合规与交付标准 | 封板完成 | `9df8a0c..8336726`（Commit 1–7 `418b65f` 为 0 文档纯代码+测试可一键合入，Commit 8 `8336726` 含 `HONOR_CODE.md` 与 `REFERENCE.md`；技术报告单独提交）+ `manifests/runs.csv`（`369` 份文件）+ `SHA256SUMS`（`371` 项 `OK`）。 |

## 剩余边界与诚实说明

1. **数值边界**：全部 **16/16 官方原参单/双卡 FP32 配置**在双模式下 100% 零越界通过；主矩阵普通模式 `6` 组超差（3 组原参 GPT-2 全量 BF16、2 组适配双卡 BF16、1 组 8→2 卡适配 FP32 `llama3_5_2gpu_tp2_sp_ovl` `BS=16` `1.20e-5` [`BS=4` 复验 `3.00e-6` 通过，批量 vs 打包 GEMM 归约顺序为候选原因]），Profile 额外 1 组 `llama3_ckpt_bfloat16_profile` 第 18 步边界 `0.010850`；`gpt2_1_bfloat16` 3×3 重复运行均复现相同跨版本差异（双端自身 spread 均为 `0.000000`，与低精度数值路径差异一致，且交付版续训自差 `0.000000` vs 上游基线 `0.019652`）。
2. **硬件范围边界**：4/8 卡 186 组官方配置待多卡 CI 补跑；沐曦 C500/C550 等国产加速卡实机（未改 `InfiniTrain-Backends` `--device maca` 与 `cu-bridge` `mcTracer`）待后续阶段补测。
