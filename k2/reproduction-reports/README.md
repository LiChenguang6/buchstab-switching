# 社区独立复现报告 / Community Reproduction Reports

形式化证明最宝贵的品质在于**可独立检验**——任何人都不必信任作者的声明，只需在自己的机器上运行 Lean 4 内核，即可亲手验证每一个推理步骤。

本目录用于收集社区成员对 [`k2/`](../README.md)（纯 Dirichlet GRH 下 $N \ge 4 \times 10^{18}$ 及结合经典有限验证后全体偶数 $N \ge 4$ 的完整 $1+2$ 形式化证明）的独立复现报告。[`v2-2026-11-29.md`](v2-2026-11-29.md) 收录维护者在已有缓存环境中执行的 v2 验收记录；我们诚挚欢迎所有独立复现者在本地从头构建并提交自己的复现报告 Pull Request。

> **[English Summary](#english-summary)** · **[复现报告模板 / Template](TEMPLATE.md)** · **[v2 开发机验收记录](v2-2026-11-29.md)** · **[MD5 锁](../verification/v2/CHECKSUMS.md5)** · **[SHA-256 锁](../verification/v2/CHECKSUMS.sha256)**

---

## 一、如何本地独立复现 `k2/`

### 1. 环境准备

- 安装 [`elan`](https://github.com/leanprover/elan)（会自动依据 `k2/lean-toolchain` 下载官方 **Lean `v4.36.0`** 工具链，内置 `lake`、`lean` 与 `leanchecker`；如另行安装了外部独立类型检查器如 `leanchecker-paranoid`、`lean4lean`、`nanoda_bin`，也可进一步执行完整导出核验）。
- Python 3（仅使用标准库，无需安装任何第三方 Python 包）。
- 仅依赖官方 Lean `v4.36.0` 与官方 Mathlib（`fc4f59e577feb1a4956671bc04ac18aaaf8cd842`），**无任何第三方 Lean 依赖仓库**。
- 资源提示：`k2/` 包含 `6,960` 个 Lean 源文件（`599,884` 行）；内存较紧张时可通过 `lake build -j <N>` 限制并行数（顶层模块及公理检查峰值内存约 `6.5 GiB`；完整导出 `all-even.ndjson` 体积约 `5.66 GB`，执行外部导出检查请预留充足内存与磁盘空间）。

### 2. 核验 MD5 / SHA-256 完整性锁

在开始构建之前，建议先核验核心规格文件、工具链锁定文件与论文 PDF 的 MD5 与 SHA-256 摘要（与 [`CHECKSUMS.md5`](../verification/v2/CHECKSUMS.md5) 和 [`CHECKSUMS.sha256`](../verification/v2/CHECKSUMS.sha256) 对齐）：

```bash
git rev-parse HEAD
cd k2

# Linux
md5sum -c verification/v2/CHECKSUMS.md5
sha256sum -c verification/v2/CHECKSUMS.sha256

# macOS (BSD 工具)
shasum -a 256 -c verification/v2/CHECKSUMS.sha256
md5 Challenge.lean AxiomsCheckK2.lean BuchstabSwitchingK2/AllEvenOnePlusTwo.lean lean-toolchain lake-manifest.json lakefile.toml ../paper/k2/main.pdf
```

### 3. 标准复现命令

```bash
cd k2

# 1) 记录工具链版本并拉取官方 Mathlib 预编译缓存
lake env lean --version
lake exe cache get

# 2) 构建完整证明库与独立挑战声明（内存紧张可加 -j <N>）
lake build Challenge BuchstabSwitchingK2

# 3) 检查公理依赖与 Challenge.lean 的定义同一性（Iff.rfl）
lake env lean AxiomsCheckK2.lean

# 4) 运行自动化完整性审计（零浮点 / 证书一致性 / 零 sorry·admit·axiom·native_decide）
python3 scripts/quick_verify.py

# 5) 使用官方 v4.36.0 内置独立内核回放主装配件模块
lake env leanchecker -v BuchstabSwitchingK2.AllEvenOnePlusTwo
```

### 4. 预期通过标准

1. `verification/v2/CHECKSUMS.md5` 与 `verification/v2/CHECKSUMS.sha256` 全部文件核验通过（特别是 `Challenge.lean` 的 MD5 `7419a9fa66a36925cbf11e4042939c45` 与 SHA-256 `0b8c7f87471eac7790454fd7228c484bb51fdf72852e5fca36e0358b83f8d61e`）。
2. `lake build Challenge BuchstabSwitchingK2` 以退出码 `0` 完成，无编译错误。
3. `lake env lean AxiomsCheckK2.lean` 输出中：
   - 所有已证明定理（包括 `BuchstabSwitchingK2.chen_above_4e18_pure_grh`、`BuchstabSwitchingK2.all_even_one_plus_two_pure_grh` 及其与 `Challenge.lean` 定义对齐的版本）的 `#print axioms` **严格仅包含** `[propext, Classical.choice, Quot.sound]`（部分可判定内核证书仅含 `[propext]`）；
   - `sorryAx` **仅出现**在独立挑战签名文件 `Challenge.lean` 的声明占位符 `_root_.all_even_one_plus_two` 上；
   - `Challenge.lean` 中五个核心谓词与库内定义全部通过 `Iff.rfl` 定义同一性检查。
4. `python3 scripts/quick_verify.py` 末尾输出：
   ```text
   QUICK VERIFICATION SUMMARY: ALL 4 CHECKS PASSED.
   ```
5. `lake env leanchecker -v BuchstabSwitchingK2.AllEvenOnePlusTwo` 输出 `replaying BuchstabSwitchingK2.AllEvenOnePlusTwo` 并以退出码 `0` 结束。

### 5. 可选：完整导出与独立外部内核复检（`leanexport` / `leanchecker-paranoid` / `lean4lean` / `nanoda_bin` / `comparator`）

若本机工具链或环境中安装了 `leanexport`、`leanchecker-paranoid`、`lean4lean` 或 `nanoda_bin`，欢迎进阶复现者追加运行完整导出检验并在报告中附带每项退出码、判词与耗时（全偶数定理的完整导出约 `5.66 GB`，v2 参考摘要见 [`export.json`](../verification/v2/export.json)：MD5 `d51f7116fb5fd57d542112ae83042d3c`，SHA-256 `f7395d97ce50e35cc258bde2fd26be27fd5e9f1b28c65f2a3464d70417fb54af`）：

```bash
cd k2
TOOLCHAIN_BIN="$(lean --print-prefix)/bin"

lake env "$TOOLCHAIN_BIN/leanexport" BuchstabSwitchingK2.AllEvenOnePlusTwo -- \
  BuchstabSwitchingK2.all_even_one_plus_two_pure_grh > all-even.ndjson
md5sum all-even.ndjson
sha256sum all-even.ndjson

"$TOOLCHAIN_BIN/leanchecker-paranoid" --from-export all-even.ndjson
"$TOOLCHAIN_BIN/lean4lean" --import all-even.ndjson

cat > nanoda-v2.json <<'JSON'
{"export_file_path":"all-even.ndjson","permitted_axioms":["propext","Classical.choice","Quot.sound"],"unpermitted_axiom_hard_error":true,"num_threads":2,"nat_extension":true,"string_extension":true,"pp_to_stdout":true,"print_success_message":true}
JSON
"$TOOLCHAIN_BIN/nanoda_bin" nanoda-v2.json

# 或运行规约对照脚本：
bash comparator/run_comparator.sh
```

每个检查器应分别保存退出码与判词；若任务遇到资源限制、中断或尚未执行，请在报告中如实记录，仅在检查器明确接受并正常退出时标记为通过。

---

## 二、如何提交复现报告 PR

1. Fork 本仓库并新建分支（例如 `docs/repro-<your-github-handle>`）。
2. 复制 [`TEMPLATE.md`](TEMPLATE.md) 为：
   ```text
   k2/reproduction-reports/<github-handle>-<YYYY-MM-DD>.md
   ```
   例如：`k2/reproduction-reports/alice-2026-11-29.md`。
3. 如实填写您的系统/硬件配置、验证的 Commit SHA、校验锁核验结果、执行的命令、构建耗时、`AxiomsCheckK2.lean` / `quick_verify.py` / `leanchecker` 输出（以及可选的外部导出内核检查输出，含成功、失败或资源限制记录）。
4. 在下方「已验证的社区复现记录」表格中追加一行指向您报告文件的链接。
5. 发起 [Pull Request](https://github.com/Visio-Vanitas/buchstab-switching/pulls)，维护者核对格式后即会合并收录。

---

## 三、已验证的社区复现记录 / Verified Community Reproductions

| 复现者 (Verifier) | 日期 (Date) | Commit | 系统与硬件 (OS / CPU / RAM) | Toolchain | 构建 / 缓存状态 (Build & Cache) | 独立内核检查 (Extra Kernel) | 报告 (Report) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 维护者开发机 (Maintainer v2) | `2026-11-29` | `c47c50856b` | `Linux container (cached shards)` | `v4.36.0` | 最终入口装配 PASS；`AxiomsCheckK2` `3.51s`；`quick_verify` `4/4` | `leanchecker` PASS (`5.55s`)；`leanexport` PASS (`300.23s`, `5.66 GB`)；外部导出核验待独立复现 | [`v2-2026-11-29.md`](v2-2026-11-29.md) |
| `@LiChenguang6` | `2026-11-30` | `ea6997f5cf` | `Rocky Linux 8.10 / AMD EPYC 9654 ×2（384 线程，共享主机）/ 1.5 TiB` | `v4.36.0` | `5h 18m`（from scratch + Mathlib cache；分批 ≤32 模块/次，`6754` oleans） | `leanchecker` PASS (`11s`) + 复现者独立审计 PASS；`leanexport` PASS（`289s`，MD5/SHA-256 与参考值一致）；`lean4lean` 未通过（外部检查器心跳预算超时）；`leanchecker-paranoid` / `nanoda_bin` 提交时尚在运行（见报告 §6） | [`LiChenguang6-2026-11-30.md`](LiChenguang6-2026-11-30.md) |
<!-- 示例行 / Example row:
| `@handle` | `2026-11-30` | `c47c50856b` | `Ubuntu 24.04 / 32c / 64 GiB` | `v4.36.0` | `XXm XXs` (from scratch + Mathlib cache) | `leanchecker` PASS + `nanoda_bin` PASS | [`handle-2026-11-30.md`](handle-2026-11-30.md) |
-->

---

## English Summary

This directory collects independent community verification reports for the Lean 4 formalization in [`k2/`](../README.md) (the pure-GRH `1 + 2` proof for all even $N \ge 4 \times 10^{18}$, yielding all even $N \ge 4$ when paired with the classical $4 \le N < 4 \times 10^{18}$ verification). [`v2-2026-11-29.md`](v2-2026-11-29.md) records the maintainer's cached-shard v2 build and audit; independent from-scratch reproductions are warmly invited.

### Quick Reproduction Steps

```bash
git rev-parse HEAD
cd k2
md5sum -c verification/v2/CHECKSUMS.md5
sha256sum -c verification/v2/CHECKSUMS.sha256
lake env lean --version
lake exe cache get
lake build Challenge BuchstabSwitchingK2
lake env lean AxiomsCheckK2.lean
python3 scripts/quick_verify.py
lake env leanchecker -v BuchstabSwitchingK2.AllEvenOnePlusTwo
```

Optional independent external kernel checks (`leanchecker` is bundled with `elan`; `leanchecker-paranoid`, `lean4lean`, and `nanoda_bin` are optional external checkers that verify the `5.66 GB` full theorem export `all-even.ndjson`, reference MD5 `d51f7116fb5fd57d542112ae83042d3c`, SHA-256 `f7395d97ce50e35cc258bde2fd26be27fd5e9f1b28c65f2a3464d70417fb54af`):

```bash
bash comparator/run_comparator.sh
# See Section 5 above for full leanexport + leanchecker-paranoid + lean4lean + nanoda_bin commands.
```

**Passing criteria:**
- `CHECKSUMS.md5` and `CHECKSUMS.sha256` pass cleanly.
- `lake build Challenge BuchstabSwitchingK2` exits `0` with zero errors.
- `AxiomsCheckK2.lean` reports strictly `[propext, Classical.choice, Quot.sound]` (or `[propext]`) on every proved theorem (`sorryAx` appears only on the standalone challenge signature `_root_.all_even_one_plus_two` in `Challenge.lean`).
- `python3 scripts/quick_verify.py` prints `QUICK VERIFICATION SUMMARY: ALL 4 CHECKS PASSED.`
- `leanchecker -v BuchstabSwitchingK2.AllEvenOnePlusTwo` exits `0`.

### Submitting Your Report

1. Copy [`TEMPLATE.md`](TEMPLATE.md) to `k2/reproduction-reports/<github-handle>-<YYYY-MM-DD>.md`.
2. Fill in your environment details, commit SHA, checksum verification, executed commands, build wall time, command outputs, and any external checker results or limitations.
3. Add a row pointing to your report in the **Verified Community Reproductions** table above and open a [Pull Request](https://github.com/Visio-Vanitas/buchstab-switching/pulls).
