# 单卡曦云 C550（64 GB）实测、10 步硬件剖析与外部后端零拷贝证据包 (`c550-20261226`)

## 1. 归档概览

| 项目 | 详情 |
| --- | --- |
| 实测硬件 | **单卡曦云 C550（64 GB，`65,536 MiB`）**，`aarch64` Kylin Linux (`4.19.90-ky10.aarch64`) |
| 编译工具链 | `GCC/G++ 13.4.0` + `cu-bridge` 桥接编译链 + 硬件级 Tracer |
| 对比基线 | 上游 `origin/master` **`9df8a0ce764ca5976d24911c77b763a3a8004c87`** vs 候选分支（`5a59fea` + 外部后端设备端零拷贝增量，两端均打入同一 8 行 `SYNC_MEASURE` 显式设备同步计时补丁与 `INFINITRAIN_CUDA_MEMPOOL_RELEASE_THRESHOLD_MB=65536` 流有序池驻留配置） |
| 2×RTX 5090 兼容性 | `infini_train/src/kernels/cuda/*` 与 `infini_train/include/dispatcher.h` **0 行修改**；`USE_CUDA=1` 编译路径下外部后端回退代码由 `#ifndef USE_CUDA` 物理隔离，零新增符号、零性能影响 |

## 2. 目录索引

| 路径 | 内容与关键实测结果 |
| --- | --- |
| [SHA256SUMS](SHA256SUMS) | 本目录全部非二进制归档文件的 SHA-256 校验清单（`shasum -a 256 -c SHA256SUMS`） |
| [source/environment-c550.txt](source/environment-c550.txt) | 远端单卡曦云 C550（64 GB）内核、GCC 13.4.0、驱动固件与基线 Commit 快照 |
| [ablation/summary_3col_64g.csv](ablation/summary_3col_64g.csv) | 六场景（`b4`/`b40`/`b80u`/`b80`/`b4_fp32`/`b4_lora_fp32`）× 三组（`baseline`/`pure_view`/`full`）2 轮 ABBA 共 **36 轮显式同步计时**汇总：步时降幅 **`-33.60% ~ -46.40%`**，大批次主场景纯视图保留 **`96.3% ~ 97.6%`** 收益，`b80` 无重算显存峰值 **`35,793 → 29,355 MiB (-6,438 MiB)`**，FP32 / LoRA 第 10 步 Loss 差 **`0.000000`** |
| `ablation/b256__*.log` | **真 64 GB（`65,536 MiB`）显存墙突破实测**：无重算 `b256`（`BS=256, T=64`）上游 `9df8a0c` 触发 `CUDA Error: out of memory (>64 GiB)`，本方案 10 步稳定运行于 **`51,016 MiB`（`1,286.4 ms/步`，`12,736 tok/s`）** |
| [ablation/runs.csv](ablation/runs.csv) & `ablation/*.log` | 36 轮同步消融逐轮原始日志（含每步 `SYNC_MEASURE`、Loss、`UsedMemHigh`、`ReservedMemHigh`） |
| [hctracer/summary_10step_64g.csv](hctracer/summary_10step_64g.csv) & [deltas_10step_64g.csv](hctracer/deltas_10step_64g.csv) | 四场景（`b4`/`b40`/`b80u`/`b80`）× 三组 **10 步完整执行零丢包（`buf_loss=false`）** 硬件核与 D2D 汇总：`narrow` 搬运核 **`4,171/6,411 → 0 (-100%)`**，广义 `layout` 核 **`5,132 → 485 (-90.55%)` / `8,012 → 645 (-91.95%)`**，总核耗时下降 **`-37.48% ~ -42.56%`**，`Pure View` D2D = **`0 B`**，`Full` D2D 与 RTX 5090 `nsys` 精确到单字节一致 |
| `hctracer/tr10_*.log` & `hctracer_10step_summary.json` | 12 组 10 步硬件追踪原始运行日志与 JSON 结构化摘要 |
| [tests/privateuse1_55_cases.log](tests/privateuse1_55_cases.log) & [tests/ctest_macos_arm64.log](tests/ctest_macos_arm64.log) | 未改官方 `InfiniTrain-Backends` 103 项签名契约与设备端零拷贝闭环 **`55/55 PASSED`**（`0 D2H / 0 H2D`、`-91.67%` 布局拷贝消减）；macOS & Linux ARM64 CPU 全量 CTest 均为 **`606 passed / 57 skipped / 0 failed (663 total)`**，单卡曦云 C550 GPU CTest 为 **`601 passed / 57 skipped / 1* 1-ULP (659 total)`** |

## 3. 本地校验命令

```bash
cd evidence/c550-20261226
shasum -a 256 -c SHA256SUMS
```
