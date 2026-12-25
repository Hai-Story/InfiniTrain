# InfiniTrain 单 `HEAD` 完整验证证据索引与复现清单（validation-20261221）

关联文档：[逐项验收](../../SUMMARY.md) · [逐组配置结果](../../RESULTS.md)

## 1. 源码身份与运行环境（以 `2450669` 为唯一候选代码基线）

全部归档文件均在 **2 × NVIDIA GeForce RTX 5090**（各 `32,607 MiB`、驱动 `595.71.05`、CC `12.0`）上以唯一冻结实现基线 **`2450669`**（tag `t2-1-benchmarked-2450669`）生成并登记于 [manifests/runs.csv](manifests/runs.csv)（共 `369` 份归档文件）。正式 CTest、统一 runner、`timing/`、`diagnostic/nsys/` 与 `gpt2-bf16-repeat/` 直接运行原样交付二进制；`synchronized/` 与 `diagnostic/resume-study/` 使用已归档的轻量计时/检查点插桩补丁（`*.diff`）。交付分支 `2026-fall-Hai-Story-T2-1` 当前 `HEAD=8336726`（非 `.md` 路径与 `2450669` 逐字节一致）。

| 项目 | 校验值 / 说明 |
| --- | --- |
| 上游基线提交 | `origin/master` = `9df8a0ce764ca5976d24911c77b763a3a8004c87`（`9df8a0c`） |
| 交付分支与提交栈 | `2026-fall-Hai-Story-T2-1`，`9df8a0c..8336726`（Commit 1–7 `418b65f` 为 0 文档纯代码+测试、逐提交 `host + cuda` 独立编译通过，1–6 `BUILD_TEST=OFF`、7 `BUILD_TEST=ON`；Commit 8 `8336726` 仅含 `HONOR_CODE.md` 与 `REFERENCE.md`） |
| 唯一验证基线（tag） | `24506698c7baca446e11f63269b7d5a2f5d1c349`（`t2-1-benchmarked-2450669`，非 `.md` 树与 `418b65f` 及 `8336726` 逐字节一致） |
| 当前树对象（Tree） | `613b24edd658b8df3aff17bec21ec216e4f5c81a` |
| 变更规模 | `218 files changed, 33,710 insertions(+), 7,365 deletions(-)` |
| 环境详情 | Ubuntu 22.04、CUDA `13.2`（`V13.2.51`）、NCCL `2.27.3`、`gcc-13`/`g++-13` `13.4.0`、CMake `3.31.10`、`clang-format-16`、`clang-tidy-18` + `InfiniTrainTidy.so`、`include-what-you-use 0.21`、`black 26.12.0`、Transformers `4.55.4`、NumPy `2.2.6`、11/11 训练与评估资产 SHA-256 `OK`（见 [source/environment-final.txt](source/environment-final.txt)） |

## 2. 目录索引

| 路径 | 内容与关键实测结果 |
| --- | --- |
| [SHA256SUMS](SHA256SUMS) | 本归档目录内全部文件的 SHA-256 校验清单 |
| [manifests/runs.csv](manifests/runs.csv) | `369` 份归档文件至 `source_commit=2450669`、`source_tree=4f8b623`、`baseline_commit=9df8a0c` 及硬件的完整映射清单 |
| [source/](source/) | [environment-final.txt](source/environment-final.txt) 与 [git-stack.txt](source/git-stack.txt) |
| [bisect/](bisect/) | [summary.csv](bisect/summary.csv) 与 [bisect-builds.log](bisect/bisect-builds.log)：9/9 提交独立 `host_rc=0, cuda_rc=0` |
| [lint/](lint/) | 6/6 静态门禁全通过（均含显式 `*_rc=0`）：`diff-check.log`、`black.log`（11/11）、`clang-format.log`、`clang-tidy-cpu.log`（235 TU）、`clang-tidy-cuda.log`（33 TU）、`iwyu.log`（210 TU，`USE_OMP:BOOL=OFF`） |
| [tests/](tests/) | 3 套 Release 全量 CTest（0 失败）：[host.log](tests/host.log)（**587 passed / 57 skipped / 0 failed，644 total，3.78 s**）、[cuda.log](tests/cuda.log)（**628 passed / 57 skipped / 0 failed，685 total，90.14 s**）、[cuda-prof.log](tests/cuda-prof.log)（**630 passed / 57 skipped / 0 failed，687 total，90.58 s**）与 [gtest-cases.log](tests/gtest-cases.log)（含 `OfficialMacaBackendSignaturesMatchCoreDispatch` 103 项签名契约与 6 组双卡集合通信/视图测试） |
| [zero-copy/](zero-copy/) | 零拷贝 v2 探针：[trace.csv](zero-copy/trace.csv)、`cpu.csv`、`cuda.csv`、`commands.json`（`alias=1` 28 类 × 1,000 = `28,000` 次全零；`alias=0` 6 类正对照 `60` 次核、`92,160 B`） |
| [micro/](micro/) | 3 轮核心微基准 [summary.csv](micro/summary.csv)（CPU `23/23`、CUDA `13/23`、BF16 `12/23` 更快）、3 轮训练尺寸 [shapes/summary.csv](micro/shapes/summary.csv)（`43/64` 更快，中位 `-17.40%`）、[stride-benchmark-cli.log](micro/stride-benchmark-cli.log)（7/7 OK）与 `sb-cuda-fp32-{final,force}.csv` |
| [synchronized/](synchronized/) | 2 轮 CUDA 显式同步计时 [comparison.csv](synchronized/comparison.csv)（`b40 -25.25%`、`b80u -27.53%`、`tp2sp -7.31%`、`cp2 -0.83%`） |
| [ablation/](ablation/) | 4 栏同步消融 [summary_4col.csv](ablation/summary_4col.csv)（`Base` / `Pure View-Stride` / `Full MEMPOOL=0` / `Full 默认 512 MiB`）：单卡与 TP 主场景纯 View/Stride 保留 **85.5%–96.6%** 完整步时收益（`b40 89.9%`、`b80u 86.7%`、`tp2sp 96.6%`；通信受限 `cp2 78.7%`） |
| [diagnostic/](diagnostic/) | [nsys/deltas.csv](diagnostic/nsys/deltas.csv)（含 `b40`/`b80u` `pure_view` 轨迹）、[fp32-b4/summary.csv](diagnostic/fp32-b4/summary.csv)、[timing/b80-32.csv](diagnostic/timing/b80-32.csv)（稳态中位 `280.53 ms`、`18,251 tok/s`）、[fp32-tp2sp/steps.csv](diagnostic/fp32-tp2sp/steps.csv)（`batch_size=4` `1/1` 通过，`3.00e-6`）、[gpt2-bf16-repeat/summary.csv](diagnostic/gpt2-bf16-repeat/summary.csv)（3×3 确定性零抖动）及 [resume-study/summary.csv](diagnostic/resume-study/summary.csv)（GPT-2 124M `src` BF16 `0.0`） |
| [audit/](audit/) | 4 套统一 runner 归档：`support/`（6/6、Loss `3/3` 普通 & Profile）、`megatron/`（12/12、Loss **`6/6` 普通 & `6/6` Profile**）、`fixture/`（非官方随机权重，12/12、Loss `3/6` 普通 & `2/6` Profile）、`matrix/`（候选 `154/156`、Loss `69/75` 普通 [`fp32: 31/32`、`bfloat16: 38/43`] & `68/75` Profile、`compare_tps` **`75/75`**、`resume.csv` 320 步点、`missing_profiles=0`） |

## 3. 快速复现命令

```bash
# 本地校验和核验
cd evidence/validation-20261221
shasum -a 256 -c SHA256SUMS

# 本地 Git 提交栈核验
cd ../../InfiniTrain
git status --porcelain
git diff --exit-code 24506698c7baca446e11f63269b7d5a2f5d1c349..HEAD -- . ':(exclude)*.md'
git diff --check 9df8a0ce764ca5976d24911c77b763a3a8004c87..HEAD

# 官方统一 runner 与消融复现（脚本未改动）
export CUDA_VISIBLE_DEVICES=0,1 NVIDIA_TF32_OVERRIDE=0 NCCL_ROOT=/path/to/nccl
bash scripts/run_models_and_profile.bash --test-config /path/to/config.json
python3 scripts/compare_loss.py <baseline_logs> <candidate_logs>   # 仅比对非 _profile.log
python3 scripts/compare_tps.py <baseline_logs> <candidate_logs>    # 默认 20% 退化门限
INFINITRAIN_PURE_LAYOUT_ABLATION=1 ./llama3 ...                    # Pure View/Stride 主路径
INFINITRAIN_CUDA_MEMPOOL_RELEASE_THRESHOLD_MB=0 ./llama3 ...       # Full (默认 CUDA 池)
```
