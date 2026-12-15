# Changelog / 变更日志

本项目遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。
This project adheres to [Semantic Versioning](https://semver.org/).

## [0.1.0] - 2026-12-15

### 新增 / Added (中文)
- 建立「William L. Jorgensen：TIP3P 水模型、OPLS 全原子力场、自由能微扰（FEP）与理性计算机辅助药物设计」化学轨道诺奖候选档案。
- 收录人物背景：William L. Jorgensen（1949-10-05 生于纽约市；普林斯顿大学 A.B. 1970；哈佛大学化学物理博士 1975，导师 E. J. Corey；Purdue 助理教授后于 1985 年任 H. C. Brown 化学教授；1990 年起耶鲁大学 Sterling 教授）。
- 收录里程碑：1983 Jorgensen–Chandrasekhar–Madura–Impey–Klein《Comparison of Simple Potential Functions for Simulating Liquid Water》J. Chem. Phys. 79:926–935（TIP3P 水模型，DOI 10.1063/1.445869）；1988 Jorgensen–Tirado-Rives《Development and Testing of the OPLS All-Atom Force Field on Conformational Energetics and Properties of Organic Liquids》JACS 110:1657–1666（DOI 10.1021/ja00214a001）；BOSS→MCPRO 蒙特卡洛统计力学模拟与 FEP 自由能微扰，2006 年 MCPRO 授权 Schrödinger 为 MCPRO+，2015 年 FEP+ 进入制药工业常规；FEP 引导的先导优化与抗 HIV、巨噬细胞迁移抑制因子（MIF）拮抗剂/激动剂、2020–21 SARS-CoV-2 主蛋白酶（Mpro/3CLpro）非肽类抑制剂、FGFR1 激酶抑制剂候选。
- 收录认可（非诺贝尔奖）：2021 科睿唯安引文桂冠化学（表彰溶液中有机与生物分子体系计算化学方法与研究，贡献于理性药物设计与合成）；2024 ACS Arthur C. Cope Award；2015 Tetrahedron Prize；2012 ACS Joel H. Hildebrand 液体理论与实验化学奖；1998 ACS Computers in Chemical and Pharmaceutical Research 奖；2011 当选美国国家科学院院士；2007 美国艺术与科学院院士。
- 诚实说明：本仓为化学轨道选题档案，「有望获奖」是基于公开热度与影响力的判断，不构成获奖预测；Jorgensen 迄今未获诺贝尔化学奖，无公开可核实正式提名；本方向为计算方法学，FEP 精度依赖力场、采样收敛与靶标经验参数化。
- 提供 Lean 4 开放命题占位 stub（`Topic.lean`，`sorry` 未完成证明）。
- 中英双语 README（`README.md` / `README.en.md`）逐条对齐。

### Added (English)
- Created the Chemistry-track Nobel-track dossier on William L. Jorgensen: the TIP3P water model, the OPLS all-atom force field, free-energy perturbation (FEP) and rational computer-aided drug design.
- Recorded biography: William L. Jorgensen (born 1949-10-05, New York City; A.B. Princeton 1970; Ph.D. chemical physics Harvard 1975, advisor E. J. Corey; assistant professor at Purdue, H. C. Brown Professor of Chemistry from 1985; Sterling Professor of Chemistry at Yale since 1990).
- Collected milestones: 1983 Jorgensen, Chandrasekhar, Madura, Impey, Klein, Comparison of Simple Potential Functions for Simulating Liquid Water, J. Chem. Phys. 79:926-935 (TIP3P, DOI 10.1063/1.445869); 1988 Jorgensen and Tirado-Rives, Development and Testing of the OPLS All-Atom Force Field on Conformational Energetics and Properties of Organic Liquids, JACS 110:1657-1666 (DOI 10.1021/ja00214a001); BOSS to MCPRO Monte Carlo statistical-mechanics simulation and FEP, MCPRO licensed to Schrödinger as MCPRO+ in 2006, FEP+ entering routine pharmaceutical use in 2015; FEP-guided lead optimization and anti-HIV agents, MIF antagonists/agonists, 2020-21 SARS-CoV-2 main protease (Mpro/3CLPro) non-peptidic inhibitors, FGFR1 kinase inhibitor candidates.
- Recorded recognition (not the Nobel): 2021 Clarivate Citation Laureate in Chemistry (methods and studies in the computational chemistry of organic and biomolecular systems in solution, contributing to rational drug design and synthesis); 2024 ACS Arthur C. Cope Award; 2015 Tetrahedron Prize; 2012 ACS Joel H. Hildebrand Award; 1998 ACS Award for Computers in Chemical and Pharmaceutical Research; US NAS member 2011; American Academy of Arts and Sciences 2007.
- Honest note: this is a Chemistry-track selection dossier; the likely-laureate label is a public-heat/influence judgment, not an award prediction; Jorgensen has not received the Nobel Prize in Chemistry to date and no publicly verifiable formal nomination was found; this is a computational-methods direction whose FEP accuracy depends on the force field, sampling convergence and target-specific empirical parameterization.
- Provided a Lean 4 open-proposition placeholder stub (`Topic.lean`, `sorry` unproved).
- Bilingual aligned READMEs (`README.md` / `README.en.md`).
