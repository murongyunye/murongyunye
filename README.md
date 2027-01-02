# 薛涵 · Xue Han

**独立研究者 · Independent Researcher**  
ORCID: [0009-0004-9277-208X](https://orcid.org/0009-0004-9277-208X)

我研究解析数论与形式化数学：关注素数模式中的奇偶障碍、筛法与圆法／Fourier 估计，以及如何用人工智能辅助数学研究，并由 Lean 内核独立检验证明。

My research interests include analytic number theory, formalized mathematics, and AI-assisted mathematical research, with emphasis on the parity barrier, sieve methods, Fourier and circle-method estimates, and machine-checked proofs in Lean.

> **研究范围 · Scope.** 以下严格区分已通过 Lean 4.37 独立复编与公理审计的定理、明确条件的归约和负知识。当前工作**没有**证明逐点强 Goldbach、孪生素数、无穷多 $n^2+1$ 素数或逐点 Legendre 猜想；UPP 仍是研究纲领与猜想，不是已证定理。  
> The entries below distinguish kernel-audited theorems, conditional reductions, and rigorous negative results. None proves the pointwise strong Goldbach, twin-prime, $n^2+1$, or Legendre conjectures; UPP remains a research programme, not a proved theorem.

## 近期阶段论文与预印本 · Recent Stage Papers and Preprints（2027-01-01 / 2027-01-02）

### [一、比较性密度一：实际素数对在几乎处处超过粗半素数代理 · Unconditional comparison density one for prime pairs and coarse squarefree semiprimes](https://github.com/murongyunye/prime-pattern-results/blob/main/paper/comparison-density-one.md)

**Han Xue · 2027-01-01 · Lean 4.37 formalization companion**

令 $G_{\mathrm{pair}}(N)$ 为偶数 $N$ 的有序双素数表示数，$H_{\mathrm{pair}}(N)$ 为特定粗平方自由半素数权的有序卷积。论文证明了无条件全频 Fourier 界，并推出：对任意 $\delta>0$，每个充分大二进块 $[X,2X)$ 中满足 $H_{\mathrm{pair}}(N)\ge G_{\mathrm{pair}}(N)$ 的偶数占比小于 $\delta$；进一步有显式 $O(X/\log X)$ 例外率。

This paper proves an unconditional full-frequency Fourier estimate and deduces that, at density-one many even integers in every sufficiently large dyadic block, the actual ordered prime-pair count strictly exceeds this explicit coarse squarefree-semiprime convolution. It is a comparison theorem, **not** a pointwise proof of Goldbach or a proof of UPP.

### [二、平方区间素数的无条件正密度 · Unconditional positive density for primes in short square intervals](https://github.com/murongyunye/prime-pattern-results/blob/main/paper/legendre-short-interval-density.md)

**Han Xue · 2027-01-01 · Stage report and Lean 4.37 companion**

无条件证明每个充分大的二进块 $[M,2M)$ 中，至少有 $\frac{11}{50}M$ 个整数 $n$ 使 $(n^2,(n+1)^2)$ 含有素数；并给出短区间三次方差界 $\sum_{n<M}(\psi_I(n)-2n)^2\le(12+o(1))M^3$、高阶偶数矩估计，以及通向密度一的条件均值平方桥。

This stage report proves an unconditional lower bound of $11M/50$ good indices per sufficiently large dyadic block, sharpens the cubic short-interval mean-square estimate, and records conditional density-one reductions. It does **not** establish Legendre's conjecture for every interval.

### [三、增长模数精确补偿与通用零秩传播障碍 · Exact growing-modulus compensation at a prescribed zero](https://github.com/murongyunye/prime-pattern-results/blob/main/paper/growing-modulus-compensation-barrier.md)

**Han Xue · 2027-01-01 · Verified negative knowledge**

从实际素数集出发，在指定偶数 $N$ 处删除全部双素数表示对，再以两端均为合数的替换元素补回；新集合保持 $N$ 的表示数为零，同时精确恢复总基数、模 $W=\mathrm{lcm}(1,\dots,\lfloor c\log N\rfloor)=N^{c+o(1)}$（$0<c<1/4$）的所有剩余类计数和有限 Fourier 系数，并精确恢复约 $N^{1/4}$ 个宏观分箱中的局部计数。

This negative-knowledge paper constructs exact finite compensations that kill all prime-pair weight at a prescribed $N$ while preserving a large family of global, modular, Fourier, and local-bin statistics. It limits generic rank-zero propagation arguments; it does **not** create a counterexample among the actual integers or disprove Goldbach.

### [四、Chen 权重半素数污染的逐点修复障碍 · A quantitative obstruction to pointwise semiprime-pollution repair in the Chen–Goldbach weight](https://github.com/murongyunye/prime-pattern-results/blob/main/paper/chen-average-pollution-obstruction.md)

**Han Xue · 2027-01-01 · Verified negative knowledge**

对现有 Chen 切换权重中由两个素数乘积形成的污染项 $W_{R_2}(N)$，证明对每个 $c<1/24$，每个充分大二进块都有偶数 $N$ 满足 $W_{R_2}(N)>c\,MS(N)$；取 $c=1/30$ 得到严格有理链 $26/1000<1/30<1/24$。因此该权重的已认证正余量不能靠统一逐点污染上界修补。有限 Euler 上界、加权矩形计数、负权误差与最终定理均经 Lean 4.37 内核验收。

This verified negative result rules out repairing the existing Chen weight by a uniform pointwise bound on its semiprime pollution with constant below $1/24$, including the certified margin $26/1000$. It does **not** refute Chen's theorem or produce an actual counterexample to Goldbach.

### [五、定量比较例外率与有号卷积障碍 · Quantitative comparison exceptions and a signed-convolution obstruction](https://github.com/murongyunye/prime-pattern-results/blob/main/paper/quantitative-exception-and-signed-obstruction.md)

**Han Xue · 2027-01-01 · Stage progress and signed diagnostic**

由显式一致 Fourier 界证明 Goldbach 比较异常数上界 $C X/\log X$；若 Fourier 界达到 $O(X/\log^pX)$，异常率精确变为 $O(X/\log^{2p-3}X)$，同时定位当前证明链停在 $p=2$ 的两处独立解析瓶颈。另以 Lean 内核验证有号恒等式 $(B-cP)*(B-cP)=H-2cJ+c^2G$、$P*(B-cP)=J-cG$ 与精确小反例：主项正或 $D*D\ge0$ 单独都不能推出素数对存在。§8 附录进一步证明 $2cJ-H$ 的偶数和具有正主项 $c^2X^2/(2\log^2X)$、$D*D$ 同尺度均值为零，且每个充分大二进块存在偶数具有显式正主项下界；这是平均与存在性，仍未证逐点 $K1$。有限数值扫描与定理分层标注；不是逐点 Goldbach。**

**形式化仓库与源码 · Audited artifacts:** [prime-pattern-results](https://github.com/murongyunye/prime-pattern-results) — 论文索引见 [`paper/README.md`](https://github.com/murongyunye/prime-pattern-results/blob/main/paper/README.md)。仓库提供相关 Lean 4.37 源码、审计文件、`SHA256SUMS.txt` 与精确复验范围；它是源码快照，不宣称为一键构建整个历史环境的发行包。

### [六、有号 Type-II 盒预算与目标定向删除 · Signed Type-II boxes and a target-directed deletion obstruction for coarse semiprime weights](https://github.com/murongyunye/prime-pattern-results/blob/main/paper/signed-type-ii-boxes-and-targeted-deletion.md)

**Han Xue · 2027-01-01 · Verified identities and negative knowledge**

把有号卷积 $BD=B*(B-cP)=H-cJ$ 精确重排为满足 $q<r<q^2$ 的素数对求和，给出有限盒预算判据；证明每个充分大二进块存在偶数使 $P*B(N)>0$。构造保持 $G,H$ 不变而令 $J$ 归零的目标定向删除模型，并确定保持 $B$ 的立方阈值 $p>(2X)^{2/3}$。合成模型不是实际素数反例，文章不证明逐点 Goldbach。

This paper records exact signed pair-set and box identities, dyadic existence for $P*B(N)>0$, a synthetic target-directed deletion countermodel, and the sharp cubic protection threshold. It is not a pointwise proof of Goldbach.

### [七、有号缺陷、障碍证书与二元 Goldbach 的阶段综述 · Signed defects, obstruction certificates, and partial progress toward binary Goldbach](https://github.com/murongyunye/prime-pattern-results/blob/main/paper/comprehensive-stage-survey-2027-01-02.md)

**Han Xue · 2027-01-02 · Comprehensive stage survey**

汇总已独立审计的比较性密度一与定量例外、有号缺陷恒等式、目标定向删除、Stage4 容量／匹配与筛法障碍、有限张量／窗／通信反例，以及早期 $L$ 路线找回的工具族；严格分层列明核验定理、有限诊断、条件输入和开放墙。不是逐点 Goldbach 或 UPP 证明。

A comprehensive map of the validated positive and negative results, separating kernel-checked theorems, finite diagnostics, conditional inputs, and open barriers.

## 最新猜想预印本 · New Conjecture Preprint（2027-01-02）

### [筛到最后一层，素数还剩多少？——素数模式的末端因子分布猜想 · Terminal-Band Distribution Conjecture for Prime-Pattern Systems](https://github.com/murongyunye/terminal-band-conjecture)

**薛涵 · Han Xue，Astra 协助推导、计算与撰稿 · 预印本 v0.1 · 2027-01-02**

令整数沿若干多项式模式同时取值，先筛到每个值自身的立方根并剔除平方值；幸存非素数恰为两个不同素数之积。本文提出在明确规定的模式族与容量条件下，记录较小素因子对数位置的**末端因子分带分布猜想**，给出基于素数定理的无条件平均基准、对朗道四题的条件推论，以及可复现的有限枚举脚本。

This preprint formulates a terminal-band distribution conjecture for surviving polynomial prime-pattern rows, with an unconditional average benchmark from the prime number theorem and a dependency-free finite probe. It is a conjecture paper, **not** a proof of Goldbach, twin primes, $n^2+1$, or Legendre, and has not been formally verified in Lean.

## 研究纲领与早期预印本 · Programme and Earlier Preprints

### [统一素数模式正性原理 · The Unified Prime-Pattern Positivity Principle (UPP)](https://zenodo.org/records/25739208)

薛涵 · Xue Han · Zenodo · 2026 · v1.0

提出一个统一的局部—整体猜想框架，探讨孪生素数、强哥德巴赫猜想、形如 $n^2+1$ 的素数与勒让德猜想。文中给出条件推论，未声称无条件证明朗道四问；它是长期研究纲领与猜想框架，不是已证定理。

This preprint proposes a conjectural local–global framework for twin primes, Goldbach representations, primes of the form $n^2+1$, and primes between consecutive squares. The implications are conditional; it is a research programme and does not prove Landau’s four problems.

[![DOI: 10.5281/zenodo.25739208](https://zenodo.org/badge/DOI/10.5281/zenodo.25739208.svg)](https://zenodo.org/records/25739208)

### [二次剩余加权丰度猜想 · Weighted Quadratic Residue Abundance Conjecture (WQRA)](https://zenodo.org/records/25668720)

薛涵 · Xue Han · Zenodo · 2026 · v1.0

中英双语研究札记，提出一条尚未证明的猜想。  
A bilingual research note proposing an unproved conjecture.

[![DOI: 10.5281/zenodo.25668720](https://zenodo.org/badge/DOI/10.5281/zenodo.25668720.svg)](https://zenodo.org/badge/DOI/10.5281/zenodo.25668720.svg)

## 致谢与外部贡献 · Acknowledgements

感谢 **ProofMesh 平台（PM 台）** 及其社区评审者、独立复算者和讨论参与者。PM 台提供的公开题目、审阅、反例、独立复算、证书交换与传播，对这里列出的阶段结果形成了重要帮助与促进，也促使我们及时修正若干过强假设、端点／归一化错误与无效路线。PM 台上的论文、证书、定理及匿名公开交流材料均归其原作者所有；这里只发布本人独立复编与审计的结果，不改署、不重发，也不把他人的论文成果计入本人成果。完整致谢与边界说明见 [prime-pattern-results/ACKNOWLEDGEMENTS.md](https://github.com/murongyunye/prime-pattern-results/blob/main/ACKNOWLEDGEMENTS.md)。