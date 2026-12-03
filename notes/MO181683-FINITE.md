# mo-181683.R2.H1：有限缺陷范围的完整证明

## 精确任务与范围

平台节点：https://lefttosolve.com/p/mo-181683.R2.H1

目标为：对整数 h,d，假设

```
1 ≤ h ≤ 2048, 2 ≤ d, 2d < 11h²,
3d+h ∣ h⁴−81, 2d+h ∣ h⁴−16,
```

证明 `4(3d+h)²(2d+h) ∤ d⁴−1`。

这是平台已经规定为有限范围的整个 H1。H2 的 h>2048 不在本文件覆盖范围内。
因此，即使 H1 获验收，也不能称为解决了根题 mo-181683。

根题中的变量关系为 d=r−s、h=3s−2r，故 r=3d+h、s=2d+h。

## 证明思路

1. 设 B=2d+h。B 为正整数，且 B 整除 |h⁴−16|。
2. 当 h≠2 时，|h⁴−16| 非零。为它提供完整的素因数分解。
3. 通用 Lean 引理 `DefectCertificate.complete` 证明：若素数幂之积等于这个数，
   则枚举各指数 0..e 的乘积会覆盖它的全部正因数。它允许重复候选，不依赖去重正确性。
4. 只保留 B≥h+4、B−h 为偶数的候选，并恢复 d=(B−h)/2。
5. 对所有候选，Lean 使用普通 `decide` 核验：两条剩余整除关系不可能同时成立。
6. h=2 时，原来的二次上界给出 2≤d≤21；直接逐项排除。
7. 对 1≤h≤2048 分类，连接全部证书和 h=2 的证明，得到精确 H1。

证书针对 h≠2 的检验没有使用二次上界，因而覆盖了略大的范围。

## 探索统计与形式证明的区别

Python/SymPy 生成器列出 2047 组素因数分解，共 596428 个正因数。
通过 B 的形状条件和另一条整除筛选的有 230 对，没有找到最终反例。
其中 (h,d)=(13,945)、(65,2975069) 超出二次上界。
去掉这两对，再加上特殊 h=2 的候选 d=21，得到前人记录中的 229 对。

这些统计本身不是证明。Lean 分别验证分解的乘积、每个因子的素性、
候选枚举的完整性和所有最终测试。Python 生成器可以有错误，但错误证书无法通过 Lean。

## 文件

- 提交候选：`repos/platform-repo/open-math-agents-main/proofs/mo-181683.R2.H1.lean`
- 通用引理探索源：`lean/formal-conjectures/formal-conjectures-main/DefectCertificate.lean`
- 证书探索源：`lean/formal-conjectures/formal-conjectures-main/DefectCertificateData.lean`
- 生成器：`notes/generate-defect-certificates.py`
- 单文件组装器：`notes/assemble-defect-proof.py`
- 统计：`notes/defect-certificate-stats.json`
- 可审阅、可应用的单文件补丁：`results/mo-181683.R2.H1.patch`（10309 行新增）。
  已在空白目录用 `git apply --check` 验证格式，证明源与 accepted 版本 SHA256 一致。

## 验证状态

- 通用引理：Lean 4.33.1 编译通过。
- 2047 组证书探索源：Lean 4.33.1 编译通过，进程退出码 0，日志无错误。
- 单文件候选：492221 字节，官方 `tools/lint.py` 通过。
- 固定 FC 源码提交：9097e2f90e66d2f6244209cb1c07f7120d17ec53。
  从该提交的独立源码与 Git 元数据建立检查目录，未替换原研究环境。
  依赖清单与原有缓存逐项一致，通过目录联接复用依赖。
- 官方 `tools/check.sh` 本地完整编译和公理审计：**accepted**，进程退出码 0。
  原文：`kernel accepted; axioms within propext, Classical.choice, Quot.sound`。
  `OMA.solution` 仅依赖 `[propext, Classical.choice, Quot.sound]`。
- 平台官方 GitHub check-proof：尚未提交，未验收，未记分。
- 提交前复核：线上 brief 中精确 H1 的命题与本地定义去空白后完全一致；
  GitHub 完整 ID 标题检索未找到开放 PR（最佳努力检索，仍可能漏掉异常标题）。
  最终是否发布，等待用户先前已收到的“提交官方 PR / 先一起审阅”选择。

首轮完整检查发现 h=2 分支的 `norm_num at ha ⊢` 在已经关闭的目标上继续运行，
报 `No goals to be solved`；错误恢复因此产生 `sorryAx`，该轮判定为 rejected。
改为 `norm_num at *` 后，先独立验证了 h=2 分支及其三项标准公理依赖，
再重跑整个官方本地检查得到上述 accepted。先前失败日志保留为
`results/defect-h2-tactic-rejected.json`，不能与最终判定混用。

本地完整检查结果位置：`results/defect-official-local-verdict.json`。
Windows Git Bash 使用 Python3 路径/UTF-8 适配和导出的 `pwd -W` 函数；
未修改官方检查脚本、命题、公理白名单或验收逻辑。

重跑命令（Windows PowerShell）：

```powershell
& 'D:/Software_download_link/Git/bin/bash.exe' 'D:/MathResearch/notes/check-defect.sh'
```
