# William L. Jorgensen：TIP3P 水模型、OPLS 全原子力场、自由能微扰（FEP）与理性计算机辅助药物设计

> 日期 / Date：2026-12-15 16:07（Asia/Shanghai）
> 学科 / Field：化学（Chemistry）
> 状态 / Status：Open — formal statement, NOT proved（开放命题，未完成证明）
> 类型：本年度有望获诺贝尔奖候选课题档案（选题判断，非获奖预测）

---

## 一、研究背景（Background）

理性药物设计（rational / computer-aided drug design, CADD）长期面对一个核心难题：给定一个靶点蛋白的三维结构，如何在合成之前定量预测一个候选小分子的结合亲和力、结合姿态与选择性，并据此在大量化合物中排序、缩小合成与测试范围。传统经验打分函数（scoring function）靠静态互补与半经验项估计结合能，误差常在数千卡/摩尔量级，难以区分结构相近、亲和力相差 1–2 个数量级的先导化合物。

William L. Jorgensen（1949-10-05 生于纽约市；普林斯顿大学 A.B. 1970；哈佛大学化学物理博士 1975，导师为 1990 年诺贝尔化学奖得主 E. J. Corey；Purdue 助理教授后于 1985 年任 H. C. Brown 化学教授；1990 年起任耶鲁大学 Sterling 教授）自 1970 年代末起，在溶液中有机与生物分子的蒙特卡洛（Monte Carlo, MC）统计力学模拟、分子力场参数化与自由能计算三个方向系统建立了可工业化的方法链，其代表性贡献包括：

1. **TIP3P 水模型（1983）**：Jorgensen、Chandrasekhar、Madura、Impey、Klein 在《J. Chem. Phys.》79:926–935（DOI 10.1063/1.445869）发表《Comparison of Simple Potential Functions for Simulating Liquid Water》，提出三点位 TIP3P 显式水模型，以刚性几何、固定键长键角与简单库仑/伦纳德-琼斯点电荷描述液态水，成为分子模拟中被引用最广的水模型之一（该文被引超过 5 万次）。
2. **OPLS 全原子力场（1988）**：Jorgensen 与 Tirado-Rives 在《JACS》110:1657–1666（DOI 10.1021/ja00214a001）发表《Development and Testing of the OPLS All-Atom Force Field on Conformational Energetics and Properties of Organic Liquids》，系统参数化 Optimized Potentials for Liquid Simulations（OPLS）全原子力场，使有机液体构象能、汽化热、密度等可被一致复现；随后推广到蛋白（OPLS-AA 蛋白力场）。
3. **BOSS → MCPRO 与 FEP**：Jorgensen 团队开发 BOSS（Biochemical and Organic Simulation System）蒙特卡洛程序，后扩展为面向生物分子的 MCPRO，采用统计微扰理论/自由能微扰（free-energy perturbation, FEP）计算溶剂化自由能、相对构象自由能与主客体/配体-蛋白相对结合自由能；2006 年 MCPRO 被 Schrödinger 公司授权为 MCPRO+，2015 年前后推出的 FEP+ 将 alchemical FEP 带入制药工业常规先导优化流程。
4. **FEP 引导的药物发现**：团队将 FEP 与合成化学结合，产出抗 HIV（HIV-1 逆转录酶/相关靶点）候选、巨噬细胞迁移抑制因子（MIF）拮抗剂与激动剂、2020–21 年快速设计的 SARS-CoV-2 主蛋白酶（Mpro/3CLPro）非肽类非共价抑制剂，以及面向乳腺癌/腺癌/星形细胞瘤的 FGFR1 激酶抑制剂候选。

## 二、待解命题（Open Question）

本档案以开放命题形式记录，不声称已证明：

> 能否建立一套可跨靶标、跨化学型迁移、不依赖靶标专属经验重参数化的自由能框架，使 OPLS/TIP3P 风格力场配合 alchemical FEP 采样，定量预测相对结合自由能（ΔΔG）与结合姿态，达到与实验亲和力排序一致、误差落在约 1 kcal/mol 量级，并对全新化学型保持外推稳健性？

这一命题涉及力场 transferability、采样收敛（慢自由度、质子化/互变异构、结合诱导构象变化）、隐式/显式溶剂与熵贡献、以及 FEP 端到端误差分解等未完全闭合的问题。`Topic.lean` 中的 `candidateStatement` 仅为占位命题（`True`），`sorry` 表示开放目标、未完成证明。

## 三、预期贡献（Expected Contribution）

- 把 FEP 从专家工具推进为可在工业药物发现中常规排序先导化合物的定量方法，减少盲目合成与试错成本。
- TIP3P 与 OPLS 为社区提供可复用、高被引的显式溶剂与有机/蛋白力场基准，支撑从溶液性质到酶反应、主客体识别的广泛模拟。
- 示范计算引导（computationally guided）与有机合成闭环：先由 FEP 排序，再合成、测活、回校。

## 四、应用场景与工艺（Applications and Workflow）

**应用场景**：小分子先导优化与亲和力排序、结合姿态与选择性预测、抗 HIV/抗病毒、抗炎（MIF）、抗肿瘤激酶抑制剂、SARS-CoV-2 主蛋白酶抑制剂等。

**计算工作流（非合成工艺）**：
1. 准备靶点晶体/同源模型与配体结构，分配质子化态与互变异构；
2. 以 OPLS-AA 力场参数化配体与蛋白，TIP3P 显式水盒子加中和离子；
3. 能量最小化、平衡 MD 或 MC 采样；
4. alchemical 路径上把配体 A 渐变为 B，分段累积自由能微扰，得相对结合自由能 ΔΔG；
5. 与实验 IC50/Ki 对照回校，排序并指导下一轮合成。

## 五、局限与风险（Limitations and Risks）

- FEP 精度依赖力场参数、采样充分性与质子化/构象假设，对柔性大、诱导契合强、共价或变构体系误差增大；跨化学型外推仍需经验校正。
- 计算药物设计为方法学领域，诺奖归属可能在多团队、多代工具间拆分，Jorgensen 个人贡献与 Karplus/Warshel 等平行贡献的权重存在叙事差异。
- 本方向为计算方法，不直接产生可分离的实验产物；临床候选到获批药物仍需长周期药学开发。

## 六、诚实边界（Honesty Boundary）

- 「有望获奖」是基于公开热度、被引影响力与 Clarivate 引文桂冠等公开信号的选题判断，**不构成获奖预测，不代表原创科研成果**；诺贝尔奖提名保密 50 年，未检索到公开可核实的正式提名记录。
- Jorgensen 迄今未获诺贝尔化学奖；2021 年 Clarivate 引文桂冠、2024 ACS Cope Award 等均非诺贝尔奖。
- 云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`Topic.lean` 中的 `sorry` 不代表已完成证明，`candidateStatement : Prop := True` 仅为仓库一致性占位。
- 划界：区别 2013 年诺贝尔化学奖 Karplus/Levitt/Warshel（QM/MM 多尺度模拟酶反应），本仓聚焦溶液中有机/生物分子蒙特卡洛、OPLS/TIP3P 力场参数化与 FEP 理性药物设计；区别已收录的 Car–Parrinello 从头算分子动力学（量子力学水平）与 d-band 计算催化。

## 七、关键资料 References

- Yale News, William Jorgensen selected as a 2021 Citation Laureate（2021-09-22）：https://news.yale.edu/2021/09/22/william-jorgensen-selected-2021-citation-laureate
- Yale News, William Jorgensen wins 2024 Arthur C. Cope Award（2023-09-13）：https://news.yale.edu/2023/09/13/william-jorgensen-wins-2024-arthur-c-cope-award-organic-chemistry
- Jorgensen Research Group 出版物与荣誉页：https://jorgensenresearch.com/publications
- Jorgensen, Chandrasekhar, Madura, Impey, Klein, J. Chem. Phys. 1983, 79, 926–935（TIP3P），DOI 10.1063/1.445869：https://doi.org/10.1063/1.445869
- Jorgensen, Tirado-Rives, JACS 1988, 110, 1657–1666（OPLS-AA），DOI 10.1021/ja00214a001：https://doi.org/10.1021/ja00214a001
- Jorgensen Group, The origin of free-energy methods（BOSS/MCPRO/FEP+ 沿革）：https://jorgensenresearch.com/legacy
- Yale Chemistry 人物页（教育与荣誉清单）：https://chem.yale.edu/profile/william-jorgensen
- 诺贝尔化学奖名录（核对已获奖项与避让）：https://www.nobelprize.org/prizes/chemistry/all-nobel-prizes-in-chemistry/

## 八、仓库结构（Repository Structure）

```
doubao-nobel-jorgensen-fep-rational-drug-design-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md       # 英文摘要，与中文章节逐条对齐
├── Topic.lean         # Lean 4 开放命题占位 stub（sorry 未证）
├── lakefile.toml     # Lake 构建配置，lean_lib 名 NobelDaily
├── lean-toolchain     # leanprover/lean4:v4.37.0-rc1
├── .gitignore         # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md       # 0.1.0 初始条目（中英双语）
```

## 九、许可（License）

本仓库内容以 Apache-2.0 许可发布，仅作公开学术档案与方法记录，不构成医疗、投资或获奖建议。
