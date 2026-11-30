# 独立复现报告 / Independent Reproduction Report

## 基本信息 / Metadata

| 项目 / Field | 内容 / Value |
| :--- | :--- |
| **复现者 / Verifier (GitHub Handle)** | `@LiChenguang6` |
| **复现日期 / Date (`YYYY-MM-DD`)** | `2026-11-30` |
| **验证提交 / Commit SHA** | `ea6997f5cf977e0df64c56f74587603fff5afe68` |
| **本地补丁 / Local Patches** | `None`（构建与核验全程 `git status --porcelain` 为空；本报告与 `README.md` 表格行是本次 PR 的唯一改动） |
| **操作系统与架构 / OS & Arch** | `Rocky Linux 8.10 (Green Obsidian) x86_64`，内核 `4.18.0-553.109.1.el8_10.x86_64` |
| **CPU 与内存 / CPU & RAM** | `AMD EPYC 9654 96-Core × 2（384 线程）/ 1.5 TiB RAM`（**共享主机**，非专用；见 §7.7） |
| **Lean 工具链版本 / Lean Toolchain** | `leanprover/lean4:v4.36.0` |
| **Mathlib 锁定提交 / Mathlib Pin** | `fc4f59e577feb1a4956671bc04ac18aaaf8cd842` |
| **验证目标 / Target Package** | `k2/` (`BuchstabSwitchingK2`, pure-GRH `1 + 2`, v2) |

---

## 1. 工具链版本与校验锁核验 / Toolchain Versions & Checksum Locks

```text
$ git rev-parse HEAD
ea6997f5cf977e0df64c56f74587603fff5afe68

$ git log -1 --format='%H %ad %s' --date=iso
ea6997f5cf977e0df64c56f74587603fff5afe68 2026-11-29 19:51:02 -0500 Update acknowledgment for independent research teams

$ git status --porcelain | wc -l
0

$ lake env lean --version
Lean (version 4.36.0, x86_64-unknown-linux-gnu, commit 611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9, Release)

$ lake --version
Lake version 5.0.0-src+611c117 (Lean version 4.36.0)

$ python3.12 --version
Python 3.12.12
（本机系统 `python3` 为 3.6.8，`scripts/quick_verify.py` 以 `python3.12` 运行；脚本只用标准库。）

$ md5sum -c verification/v2/CHECKSUMS.md5
Challenge.lean: OK
AxiomsCheckK2.lean: OK
BuchstabSwitchingK2/AllEvenOnePlusTwo.lean: OK
lean-toolchain: OK
lake-manifest.json: OK
lakefile.toml: OK
../paper/k2/main.pdf: OK
（exit code 0）

$ sha256sum -c verification/v2/CHECKSUMS.sha256
Challenge.lean: OK
AxiomsCheckK2.lean: OK
BuchstabSwitchingK2/AllEvenOnePlusTwo.lean: OK
lean-toolchain: OK
lake-manifest.json: OK
lakefile.toml: OK
../paper/k2/main.pdf: OK
（exit code 0）
```

提交关系补充核验：

```text
$ git merge-base --is-ancestor c47c50856b HEAD ; echo exit=$?
exit=0
$ git rev-list --count c47c50856b..HEAD
11
$ git diff --name-only c47c50856b..HEAD -- '*.lean' | wc -l
0
```

即 `verification/v2` 锁定的提交 `c47c50856b` 是本次 HEAD 的祖先，相隔 11 个提交，且这 11 个提交**没有改动任何 `.lean` 文件**（仅 `README*.md`、`k2/README.md`、本目录文档、`CHECKSUMS.*`、`paper/k2/*`）。

仓库内不含任何预编译产物：`git ls-files | grep -cE '\.olean$|\.ilean$|/\.lake/'` = `0`。`k2/` 自身的全部 olean 均由本次构建从源码生成。

---

## 2. 执行的命令 / Commands Executed

```bash
# 0) 干净检出（服务器端全新克隆；无子模块；无 .lake；无任何 olean）
git clone https://github.com/Visio-Vanitas/buchstab-switching.git
cd buchstab-switching/k2

# 1) 校验锁 + 工具链版本（见 §1）

# 2) 官方 Mathlib 预编译缓存（仅 Mathlib，不含 k2 自身任何产物）
ulimit -n 65536          # 默认 1024 会让缓存解压报 "No file descriptors available (os error 24)"
lake exe cache get       # exit 0, 24 s, "Decompressed 6585 already-cached file(s)"

# 3) 构建完整证明库与挑战声明
#    本工具链的 lake build 没有 -j/--jobs，也不按 CPU 亲和性掩码决定并行度，
#    因此在共享主机上用「拓扑分批」限制并发（详见 §3、§7.7）：
nice -n 19 taskset -c 0-47 lake build +<Mod1> ... +<ModN>          # 逐批，每批 ≤32 个模块
nice -n 19 taskset -c 0-47 lake build Challenge BuchstabSwitchingK2 # 官方命令（最终确认）

# 4) 公理与定义对齐检查
lake env lean AxiomsCheckK2.lean

# 5) 自动化完整性审计
python3.12 scripts/quick_verify.py

# 6) 官方内置独立内核回放
lake env leanchecker -v BuchstabSwitchingK2.AllEvenOnePlusTwo

# 7) 复现者自带的独立审计文件（不属于仓库，放在仓库工作树之外）
lake env lean /home/swz/buchstab/audit/IndependentAudit.lean
```

---

## 3. `lake build` 结果与耗时 / `lake build` Result & Wall Time

- **退出码 / Exit code:** `0`（官方命令 `lake build Challenge BuchstabSwitchingK2`）
- **构建耗时 / Wall time:** 从第一次 `lake build`（`10:22:22`）到最终成功（`15:40:27`）共 **5 小时 18 分**，其中包含一次失控调用的终止与清理、多次分批参数调整（见 §7.7）；最后一次连续分批阶段（phase-8 + phase-9，`11:56:24`–`15:40:27`）为 **3 小时 44 分**，其中收尾的 phase-9（每批 ≤32 个模块）为 `1012 s`
- **缓存状态 / Cache status:** `Mathlib via lake exe cache get（官方 Mathlib 预编译产物）; k2/ built from scratch`
- **峰值内存（可选）/ Peak RAM (optional):** 成功阶段我方账号 lean/lake 进程 PSS 峰值 **59.1 GB**（守卫心跳采样）；失控的 phase-7 曾达 777 GB（已终止，见 §7.7）
- **并行度（如指定）/ Parallelism (if set):** `分批（每批 16 / 24 / 32 / 40 个模块，逐阶段调整）+ nice -n 19 + taskset -c 0-47`
- **分批统计:** `275` 个批次全部 `exit 0`，`0` 个失败批次
- **产物:** `oleans_total=6754`（官方命令的模块闭包；`lakefile.toml` 中 `defaultTargets = ["BuchstabSwitchingK2"]`，`lean_lib` 未设 `globs`，即以根模块 `BuchstabSwitchingK2` 与 `Challenge` 为入口的传递闭包。维护者 `stats.json` 记 `entrypoint_source_modules: 6755`，与实测差 1；其 `olean_files: 6953` = 6754 + 199 个不在入口闭包内的 `FiniteSlabs` 模块，与我的可达性分析一致）

```text
$ nice -n 19 taskset -c 0-47 lake build Challenge BuchstabSwitchingK2
info: BuchstabSwitchingK2/FiniteSlabs/SwAuditChunks/SwTripleMassSoundStrips.lean:208:19: Try this:
  [apply] ring_nf
  
  The `ring` tactic failed to close the goal. Use `ring_nf` to obtain a normal form.
    
  Note that `ring` works primarily in *commutative* rings. If you have a noncommutative ring, abelian group or module, consider using `noncomm_ring`, `abel` or `module` instead.
Build completed successfully (21731 jobs).
final_build_exit=0 final_elapsed_s=4
oleans_total=6754
```

说明：上面两段 `info:` 是 `ring` 策略的改写建议（信息级，不是错误或警告）；该模块在最终官方命令中被重新编译一次并通过。`AxiomsCheckK2.lean` 的输出中没有任何 `error` / `warning` 行。

---

## 4. `AxiomsCheckK2.lean` 与 `#print axioms` 输出 / Axiom & Definitional Alignment Output

```text
$ lake env lean AxiomsCheckK2.lean          # exit 0, 5 s
'allEvenPrimePlusAlmostPrime_agrees' depends on axioms: [propext, Classical.choice, Quot.sound]
'dirichletLNonvanishingRightOfHalf_agrees' depends on axioms: [propext, Classical.choice, Quot.sound]
'upstreamGRHPremise_agrees' depends on axioms: [propext, Classical.choice, Quot.sound]
'dirichletLZerosOnLine_agrees' depends on axioms: [propext, Classical.choice, Quot.sound]
'primitiveDirichletLZerosOnLine_agrees' depends on axioms: [propext, Classical.choice, Quot.sound]
'riemannZetaZerosOnLine_agrees' depends on axioms: [propext, Classical.choice, Quot.sound]
...
'chen_above_4e18_pure_grh'' depends on axioms: [propext, Classical.choice, Quot.sound]
'all_even_one_plus_two_pure_grh'' depends on axioms: [propext, Classical.choice, Quot.sound]
...
'BuchstabSwitchingK2.chen_above_4e18_pure_grh' depends on axioms: [propext, Classical.choice, Quot.sound]
'BuchstabSwitchingK2.all_even_one_plus_two_pure_grh' depends on axioms: [propext, Classical.choice, Quot.sound]
'BuchstabSwitchingK2.all_even_one_plus_two_of_switched' depends on axioms: [propext, Classical.choice, Quot.sound]
'BuchstabSwitchingK2.all_even_one_plus_two_of_cited_premises' depends on axioms: [propext, Classical.choice, Quot.sound]
'BuchstabSwitchingK2.all_even_one_plus_two_of_small_tail' depends on axioms: [propext, Classical.choice, Quot.sound]
'all_even_one_plus_two' depends on axioms: [propext, sorryAx, Classical.choice, Quot.sound]
```

统计（对 `axiomscheck.out` 的 500 行输出做完整解析，共 **250 条 `#print axioms` 输出**）：

| 公理集合 | 条数 |
| :--- | :--- |
| `[propext, Classical.choice, Quot.sound]` | 223 |
| `[propext]` | 20 |
| `[propext, Quot.sound]` | 3 |
| 不依赖任何公理 | 3 |
| `[propext, sorryAx, Classical.choice, Quot.sound]` | 1 |

**唯一带 `sorryAx` 的声明是挑战占位 `_root_.all_even_one_plus_two`**（`Challenge.lean` 中的独立签名），与 README 的通过标准一致。`Challenge.lean` 中五个核心谓词与库内定义的对齐检查（`Iff.rfl`）全部通过（`example` 形式，成功时无输出）。

---

## 5. `scripts/quick_verify.py` 与 `leanchecker` 输出 / Integrity Audit & Module Replay

```text
$ python3.12 scripts/quick_verify.py          # exit 0, 9 s
[1/4] AST ZERO-FLOAT & DECIMAL-TRAP AUDIT
  PASS scripts/certify_pure_grh_1p2.py: ZERO_FLOAT_LEAKS=[]
  PASS scripts/quick_verify.py: ZERO_FLOAT_LEAKS=[]
  PASS scripts/sieve_core/__init__.py: ZERO_FLOAT_LEAKS=[]
  PASS scripts/sieve_core/constants.py: ZERO_FLOAT_LEAKS=[]
  PASS scripts/sieve_core/interval.py: ZERO_FLOAT_LEAKS=[]
  PASS Decimal Inexact/Rounded traps armed, Iv.sqrt outward check on [2, 200)
[2/4] NAMING & PURE-GRH ISOLATION HYGIENE: PASS (0 forbidden terms, 0 B1/B2/plateau symbols)
[3/4] PURE-GRH CERTIFICATE CONSISTENCY: PASS (Bochner-Sqfree premise-free quad 10^287 net=+0.001138, Bochner premise-free quad 10^301 net=+0.004041, PolySpline premise-free quad 10^478 net=+0.004049, Parzen quad 10^316 net=+0.001251, Sharp 10^1668)
[4/4] LEAN 4 KERNEL HYGIENE
  PASS 6959 Lean files contain zero sorry/admit/axiom/native_decide

QUICK VERIFICATION SUMMARY: ALL 4 CHECKS PASSED.

$ lake env leanchecker -v BuchstabSwitchingK2.AllEvenOnePlusTwo     # exit 0, 11 s
replaying BuchstabSwitchingK2.AllEvenOnePlusTwo
```

说明：`[4/4]` 扫描的 6959 个文件是 `BuchstabSwitching/` 与 `BuchstabSwitchingK2/` 下的全部 Lean 文件；`Challenge.lean` 与 `comparator/ChallengeK2Reduction.lean` 按设计不在扫描范围内（它们包含挑战签名的 `sorry` 占位）。`k2/` 下被 git 跟踪的 `.lean` 文件共 6961 个。

### 5.1 复现者自带的独立审计（不属于仓库）

我另写了一份审计文件（放在仓库工作树之外，不改动仓库），用**自己从零写出的** GRH 前提、小偶数前提与 1+2 结论（不引用库内任何定义）去调用库定理，并做 `rfl` 定义对齐与公理审计：

```text
$ lake env lean /home/swz/buchstab/audit/IndependentAudit.lean     # exit 0, 4 s
BuchstabSwitchingK2.all_even_one_plus_two_pure_grh : BuchstabSwitchingK2.External.DirichletLNonvanishingRightOfHalf →
  BuchstabSwitchingK2.External.SmallEvenPremise → BuchstabSwitchingK2.AllEvenPrimePlusAlmostPrime 2
BuchstabSwitchingK2.chen_above_4e18_pure_grh : BuchstabSwitchingK2.External.DirichletLNonvanishingRightOfHalf →
  ∀ (N : ℕ), 4 * 10 ^ 18 ≤ N → Even N → ∃ p m, Nat.Prime p ∧ 0 < m ∧ N = p + m ∧ Ω m ≤ 2
BuchstabSwitchingK2.CitedPremises.smallEven_below_200 : BuchstabSwitchingK2.CitedPremises.SmallEvenRangePremise 4 200
'verifier_all_even_one_plus_two' depends on axioms: [propext, Classical.choice, Quot.sound]
'verifier_above_4e18' depends on axioms: [propext, Classical.choice, Quot.sound]
'BuchstabSwitchingK2.all_even_one_plus_two_pure_grh' depends on axioms: [propext, Classical.choice, Quot.sound]
'BuchstabSwitchingK2.chen_above_4e18_pure_grh' depends on axioms: [propext, Classical.choice, Quot.sound]
'BuchstabSwitchingK2.CitedPremises.smallEven_below_200' depends on axioms: [propext, Classical.choice, Quot.sound]
'all_even_one_plus_two' depends on axioms: [propext, sorryAx, Classical.choice, Quot.sound]
ENV SCAN: theorems=455495 other_decls=293833 axiom_decls=12
  AXIOM DECL: Classical.choice
  AXIOM DECL: lcVoid
  AXIOM DECL: lcCast
  AXIOM DECL: lcErased
  AXIOM DECL: Quot.lcInv
  AXIOM DECL: isScalarObj
  AXIOM DECL: lcProof
  AXIOM DECL: sorryAx
  AXIOM DECL: Quot.sound
  AXIOM DECL: propext
  AXIOM DECL: lcAny
  AXIOM DECL: lcUnreachable
```

审计要点：

- 我自写的 `VerifierGRH` / `VerifierSmallEven` / `VerifierAllEvenOnePlusTwo` / `VerifierAbove4e18` 与 `_root_.DirichletLNonvanishingRightOfHalf`、`BuchstabSwitchingK2.External.DirichletLNonvanishingRightOfHalf`、`BuchstabSwitchingK2.External.SmallEvenPremise`、`_root_.AllEvenPrimePlusAlmostPrime 2`、`BuchstabSwitchingK2.AllEvenPrimePlusAlmostPrime 2` 全部 `rfl` 定义相等；`External.finiteCutoff = 4 * 10^18` 与 `Ω m = BuchstabSwitchingK2.omegaMult m` 也 `rfl` 相等。
- 环境公理扫描：导入 `BuchstabSwitchingK2.AllEvenOnePlusTwo` 与 `Challenge` 后的整个环境里只有 **12 个 axiom 声明**，全部是 Lean 自带的 `propext` / `Classical.choice` / `Quot.sound` / `sorryAx` 与编译器内部 `lc*` / `isScalarObj`；**库内没有新增任何自定义公理**。

---

## 6. 可选：完整导出与独立外部内核检验器输出 / Optional External Export Checkers

- **导出文件 MD5 / Export MD5:** `d51f7116fb5fd57d542112ae83042d3c`（与 `verification/v2/export.json` 的参考值一致）
- **导出文件 SHA-256 / Export SHA-256:** `f7395d97ce50e35cc258bde2fd26be27fd5e9f1b28c65f2a3464d70417fb54af`（与参考值一致）
- **工具 / Checker(s) used:** `leanexport`（通过）、`lean4lean --import`（未通过，见下）、`leanchecker-paranoid --from-export` 与 `nanoda_bin`（本次提交时尚在运行，未完成）
- **结果与耗时 / Result & wall time:** `leanexport` PASS（289 s，5,665,725,784 字节）；`lean4lean` FAIL（exit 1，1461 s，外部检查器确定性心跳预算超时）；`leanchecker-paranoid` / `nanoda_bin` **未完成即停**（分别运行 5 小时 16 分 / 3 小时 10 分后按复现者安排停止，无判词）

```text
$ lake env "$TOOLCHAIN_BIN/leanexport" BuchstabSwitchingK2.AllEvenOnePlusTwo -- \
    BuchstabSwitchingK2.all_even_one_plus_two_pure_grh > all-even.ndjson
leanexport_exit=0 elapsed_s=289
export_bytes=5665725784
d51f7116fb5fd57d542112ae83042d3c  all-even.ndjson
f7395d97ce50e35cc258bde2fd26be27fd5e9f1b28c65f2a3464d70417fb54af  all-even.ndjson

$ "$TOOLCHAIN_BIN/lean4lean" --import all-even.ndjson
... （前略：逐条声明的重检计时）
[anonymous]:thmDecl BuchstabSwitchingK2.FiniteSlabs.SwAuditChunks.momStep_8_47T_1_1._proof_1: lean4lean took 1116
[anonymous]:thmDecl BuchstabSwitchingK2.FiniteSlabs.SwAuditChunks.momInit_8_47T_1._proof_1: lean4lean took 7804
uncaught exception: at BuchstabSwitchingK2.FiniteSlabs.SwAuditChunks.momTraj_8_47T_1: (kernel) deterministic timeout
lean4lean_exit=1 elapsed_s=1461

$ "$TOOLCHAIN_BIN/leanchecker-paranoid" --from-export all-even.ndjson
（运行 5 小时 16 分后停止，无输出、无判词；未完成）

$ "$TOOLCHAIN_BIN/nanoda_bin" nanoda-v2.json          # num_threads = 8
（运行 3 小时 10 分后停止，无输出、无判词；未完成）
```

判读与说明：

- 导出文件与维护者 `verification/v2/export.json` 的参考摘要**逐位一致**（MD5 与 SHA-256 均相同），说明我在干净检出上从零重建得到的证明项与维护者环境中的完全一致。
- `lean4lean` 的失败是**外部检查器自身的确定性心跳预算超时**，不是类型错误：`momTraj_8_47T_1` 的证明是 `simp only […] ; exact momStep_8_47T_1_1`，后者是 `decide +kernel` 的大型动态规划判定；同一声明在本次构建中由官方 Lean 内核正常检查通过（`SwMomTrajTabOk_8a.lean` 编译成功），`leanchecker` 回放也通过。`lean4lean` 的 `--config` 只暴露 `etaExpand / inductiveFuel / lazyDelta / recDepth / whnf / whnfEager` 六个内核旋钮，没有心跳预算项，`-D` 参数不被接受，因此无法用更大的预算重跑。按仓库规则，这一项记为**未通过**，不记为通过。
- `leanchecker-paranoid` 与 `nanoda_bin` **未完成**：两者要从导出文件重检全部约 45 万条定理，运行 5 小时 16 分 / 3 小时 10 分后仍无任何输出，耗时远超预期；为不继续占用共享主机资源（合计约 9 核 / 33 GB），复现者按安排将它们停止。按仓库规则，本节不把它们标为通过，也不据此对证明作任何结论。

---

## 7. 限制与备注 / Limitations & Notes

### 7.1 结论摘要

- 从干净检出重建成功：`k2/` 自身的全部 olean 由本次构建从源码生成（仓库不含任何预编译产物），官方四条通过标准全部满足（退出码与输出见 §3–§5）。
- 主定理类型确实是「1+2」：`∀ N, 4 ≤ N → Even N → ∃ p m, Nat.Prime p ∧ 0 < m ∧ N = p + m ∧ Ω m ≤ 2`。
- 「纯 GRH」这一表述需要精确化：顶层全体偶数定理比挑战签名多一条前提 `External.SmallEvenPremise`（见 7.2）。

### 7.2 与挑战签名 `Challenge.lean` 的差异（重要，如实记录）

- `Challenge.lean` 里的独立挑战签名 `_root_.all_even_one_plus_two` 仍是 `sorry` 占位（`#print axioms` 显示 `sorryAx`）。这是仓库的设计：挑战文件是给外部验证者使用的签名，不是库定理。
- 库内**已证明**的定理是
  `BuchstabSwitchingK2.all_even_one_plus_two_pure_grh (hGRH : External.DirichletLNonvanishingRightOfHalf) (hSmall : External.SmallEvenPremise) : AllEvenPrimePlusAlmostPrime 2`。
- `External.SmallEvenPremise` 展开为
  `∀ N : ℕ, Even N → 4 ≤ N → N < 4 * 10^18 → ∃ p q : ℕ, Nat.Prime p ∧ Nat.Prime q ∧ p + q = N`。
  仓库内核只证明了 `N < 200` 的部分（`External.CitedPremisesK2.smallEven_below_200`，`decide +kernel`），`[200, 4 * 10^18)` 由 `finiteSmallEven_of_tail` 归约为外部引用前提。该区间对应已发表的计算验证（Oliveira e Silva–Herzog–Pardi, *Math. Comp.* 83 (2014) 2033–2060, DOI 10.1090/S0025-5718-2013-02787-1），我核对过该文献确实覆盖到 4·10^18。
- 因此严格表述是：**在「Dirichlet GRH」+「4·10^18 以下偶数二素数和的已发表计算验证」两条前提下**，全体偶数 N ≥ 4 的 1+2 成立；只有 `N ≥ 4·10^18` 的部分（`chen_above_4e18_pure_grh`）才是仅依赖 GRH。`k2/README.md` 对此表述准确；若把 `all_even_one_plus_two_pure_grh` 简称为「仅假设 GRH」则不准确。

### 7.3 上游 GRH 前提的溯源

- `External.DirichletLNonvanishingRightOfHalf` 以及 `Challenge.lean` 中另外三个谓词（`RiemannZetaZerosOnLine`、`DirichletLZerosOnLine`、`PrimitiveDirichletLZerosOnLine`）与上游仓库 `lsernau/grh-lean`（提交 `72fead102f663d5c7a407964a13dc0cf9d977207`）的 `grh-compact/src/Statements.lean` **逐字一致**（UTF-8 字节比对 `identical=True`）。
- 也就是说 GRH 前提是外部引用的 `Prop` 参数，库内没有自定义公理；`CitedPremisesK2.UpstreamGRHPremise` 只是它的 `abbrev`。

### 7.4 证书可靠性的一个实现细节（无可靠性缺口）

- `FiniteSlabs/SwAuditChunks/SwAllChunksOfTripleMass.lean` 中 `switched_all18_bound_of_tripleMass` 的形式参数含一条 `checkCellCert … = true` 假设（绑定为 `_hchk`，证明中未使用）。
- 证书有效性的实际来源是**无条件**的内核 `decide +kernel` 分片定理（`swCellCheck_XX_ok`、`swF1Rounded_XX_ok`、`groupDisjoint_XX_ok`、`decompExtra_XX_ok`）。我核对了这些 `*_ok` 定理的陈述确为 `… = true` 且不带前提。
- 结论：这条未使用的假设不影响可靠性——实际证明比它声称的更强，不存在「证书未被检查」的缺口。

### 7.5 构建前的静态源码审计（k2/ 全量）

- 无 `native_decide`、无 `unsafe`、无 `implemented_by`、无 `extern`、无自定义 `axiom` 声明（这些词只出现在注释中）。
- 无 `set_option debug.*` / `skipKernelTC` / `byAsSorry`。
- `sorry` 只出现在 `Challenge.lean` 与 `comparator/ChallengeK2Reduction.lean`（挑战签名与对照规约）。
- 证书判定一律 `decide +kernel`（内核归约，不信任编译器）。

### 7.6 逐行数学审阅（未发现可疑之处）

审阅过的核心文件与要点：

- `Sieve/ChenSwitching/Soundness.lean`：坏点权重 ≥ 2 的分类讨论 + 双计数；`switchingBalance1p2 > 0 ⟹ ∃ p, Ω(N − p) ≤ 2`。
- `Core/ShiftedPrimesK2/ChenPinch.lean`：`omegaMult_le_two_of_chen_pinch`（pinch 条件 ⟹ Ω ≤ 2）。
- `Core/MultiplicativeOmega.lean`、`Core/ShiftedPrimesK2/Sets.lean`：Ω 的乘法性与移位素数集合的定义。
- `AllEvenOnePlusTwo.lean`、`AllEvenAssembly.lean`：区间拼接 `[4, 4e18)` / `[4e18, 10^1600]` / `[10^1600, 10^25000]` / `[10^25000, ∞)` 无缝，各段定理只依赖 GRH（及小偶数前提）。
- `TailPureGRH/EastTrackClosure.lean`、`TailPureGRH/TailPureGRH.lean`、`TailPureGRH/SmoothedBSetDispersion.lean`：尾部 B-集链，仅由 GRH 推出。
- `PureGRHShowcaseK2.chen_above_sqfree_const_smooth_pure_grh`：非负有理权 → 加权切换余额为正 → 存在性。
- `SwAuditChunks/SwAllChunksOfTripleMass.lean`、`SwAuditChunks/SwitchedAllChunks.lean`：18 分块切换和上界与证书。
- `External/CitedPremisesK2.lean`、`External/Bridge.lean`：外部前提打包。
- `FiniteSlabs/OrdAuditChunks/OrdinaryAllChunks.lean`、`FiniteSlabs/CoarseLinearBridge.lean`：普通分块与粗线性桥。
- `External/SmoothExplicitFormula/BochnerWeilExplicitFormula.lean`：显式公式由 GRH 证出；`External/SmoothedBilinearDispersion.lean`：无条件。

### 7.7 资源与构建过程（如实记录）

- 本次构建在**共享主机**（AMD EPYC 9654 × 2，384 线程 / 1.5 TiB）上进行，非专用机。按用户与协作约定，我方占用不超过空闲资源的 25%、他人任务优先；主机上运行着资源守卫（超限会自动暂停我方 lean 进程）。守卫 v5 的心跳记录显示：成功阶段我方账号 CPU 峰值 16 核（收尾阶段按用户许可短暂提到 32 核）、PSS 峰值 59.1 GB，`stopped=0`，自 11:59 起零次 THROTTLE。
- **对其他复现者有用的发现**：本仓库 `lean-toolchain` 的 Lake（`5.0.0-src+611c117`）**没有 `-j` / `--jobs` 选项**（`lake build -j 16` → `error: unknown short option '-j'`，exit 1；`--jobs 16` → `unknown long option`），并且**不按 CPU 亲和性掩码决定并行度**——`taskset -c 0-47 lake build …` 仍会按 `nproc` 派生进程。因此 README 中「内存紧张可加 `-j <N>`」的建议在本工具链上不可用，内存只能靠分批控制。
- 构建阶段史（全部如实记录）：
  - phase-1（`10:22:22` 起）：`taskset -c 0-16 lake build`（默认目标）。Lake 自开 383 个并行进程，我方内存峰值 815 GB，被我主动中止（`phase1_stopped_by_verifier=1`）。
  - phase-2（`11:09:14`）：`lake build -j 16` → 不支持，exit 1。
  - phase-3（`11:15:06` / `11:16:57`）：改用拓扑分批驱动；首批因 `batches.txt` 为 CRLF 报 `unknown module [anonymous]`，exit 1；改 LF 后正常。
  - phase-4（`11:25:30`）/ phase-5（`11:43:09`）/ phase-6（`11:45:56`）：分批驱动，每批 16 / 24 / 40 个模块，`nice -n 19 taskset -c 0-47`，退出码全 0。
  - phase-7（`11:52:50`）：尝试改用官方单条命令 `lake build Challenge BuchstabSwitchingK2`（误以为 `taskset` 能限制 Lake 的并行度）。Lake 立即派生 328 个 lean 进程，我方 RSS 升到 380 GB（守卫按硬上限介入），被我终止；终止前记录了在飞模块的 `-o` 路径，终止后删除了这些模块的 olean/ilean/.c/.setup.json，避免截断产物被误判为最新。
  - phase-8（`11:56:24`）：回到分批（每批 ≤ 16 个模块），并发恒为 16，退出码全 0。
  - phase-9（`15:23:31`–`15:40:27`，`1012 s`）：按用户许可把每批提到 ≤ 32 个模块，完成最后 267 个模块；随后执行官方命令 `lake build Challenge BuchstabSwitchingK2`（exit 0，`21731 jobs`）。
- 缓存：`lake exe cache get` 在默认 `ulimit -n 1024` 下会报 `No file descriptors available (os error 24)`，需先 `ulimit -n 65536`。
- Python：服务器系统 `python3` 为 3.6.8，`scripts/quick_verify.py` 用 `python3.12` 运行（脚本只用标准库）。

### 7.8 未做的事

- 未在专用机上运行（共享主机，无法独占）。
- 未运行 `bash comparator/run_comparator.sh`（可选项）。
- 完整导出与外部内核复检：见 §6（`leanexport` 通过且摘要与参考值一致；`lean4lean` 未通过；`leanchecker-paranoid` 与 `nanoda_bin` 未完成即停）。
- 未改动仓库任何源码；除本报告与 `README.md` 表格行外无任何提交内容。
