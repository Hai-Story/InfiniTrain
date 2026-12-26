# InfiniTrain T2-1 Validation Evidence (`t2-1-evidence`)

本独立数据分支归档 **InfiniTensor 2026 秋季大赛 T2-1** 提交分支 `2026-fall-Hai-Story-T2-1`（当前 `HEAD=8336726330ba87390742020bb0faa4e6dfcad0a4`；Commit 1–7 `418b65f` 为 0 文档纯代码+测试，Commit 8 `8336726` 仅含 `HONOR_CODE.md` 与 `REFERENCE.md`；非 `.md` 源码树与实测锚点 `24506698c7baca446e11f63269b7d5a2f5d1c349` 逐字节一致）在 **2 × NVIDIA GeForce RTX 5090** 上的 **93 组配置逐组结果大表** 与 **369 份实测归档文件**，不污染待合入 `master` 的代码主分支。完整技术报告已通过赛事渠道单独提交。

- [逐组配置结果与每步 Loss 大表（RESULTS.md）](RESULTS.md)
- [赛题第 7/8 节逐项验收对照表（SUMMARY.md）](SUMMARY.md)
- [证据索引与复现清单（evidence/validation-20261221/README.md）](evidence/validation-20261221/README.md)
- [归档文件溯源清单（evidence/validation-20261221/manifests/runs.csv）](evidence/validation-20261221/manifests/runs.csv)
- [SHA-256 校验清单（evidence/validation-20261221/SHA256SUMS，371 项）](evidence/validation-20261221/SHA256SUMS)

## 补充归档：单卡曦云 C550（64 GB）实测、10 步硬件剖析与未改外部后端零拷贝证据包

在完全不改动 `infini_train/src/kernels/cuda/*` 与 `dispatcher.h`（确保 `2 × RTX 5090` 既有结果 100% 零回归）的前提下，补齐未改外部 `InfiniTrain-Backends`（`kPrivateUse1` / `--device maca`，`103/103` 官方签名零改动）设备端零拷贝闭环（`0 D2H / 0 H2D`、`48 → 4 [-91.67%]`、`55/55` 契约单测）及 **单卡曦云 C550（64 GB）** 36 轮同步消融与 10 步零丢包硬件剖析归档：

- [单卡曦云 C550 证据索引与复现说明（evidence/c550-20261226/README.md）](evidence/c550-20261226/README.md)
- [六场景 36 轮 ABBA 同步消融汇总（evidence/c550-20261226/ablation/summary_3col_64g.csv）](evidence/c550-20261226/ablation/summary_3col_64g.csv) · [逐轮记录（runs.csv）](evidence/c550-20261226/ablation/runs.csv)
- [10 步零丢包硬件核发射与 D2D 汇总（evidence/c550-20261226/hctracer/summary_10step_64g.csv）](evidence/c550-20261226/hctracer/summary_10step_64g.csv) · [降幅对照（deltas_10step_64g.csv）](evidence/c550-20261226/hctracer/deltas_10step_64g.csv)
- [未改外部后端 `55/55` 零拷贝契约单测日志（evidence/c550-20261226/tests/privateuse1_55_cases.log）](evidence/c550-20261226/tests/privateuse1_55_cases.log)
- [SHA-256 校验清单（evidence/c550-20261226/SHA256SUMS，59 项）](evidence/c550-20261226/SHA256SUMS)
