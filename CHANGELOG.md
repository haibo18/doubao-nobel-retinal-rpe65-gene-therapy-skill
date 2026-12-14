# Changelog / 更新日志

All notable changes to this project are documented here.
本项目的所有重要变更均记录于此。

The format is based on Keep a Changelog, and this project adheres to
Semantic Versioning. 格式基于 Keep a Changelog，项目遵循语义化版本。

## [0.1.0] - 2026-12-14

### Added / 新增

- Initial public repository for the Physiology or Medicine Nobel-track topic
  'In-vivo AAV gene replacement for biallelic RPE65 Leber congenital amaurosis:
  Luxturna (voretigene neparvovec-rzyl) and the Bennett–High–Maguire clinical
  translation (2026 Breakthrough Prize in Life Sciences). Animal-model
  foundation: RPE65-mutant Swedish Briard (Aguirre–Acland–Narfström 1998,
  Mol. Vis. 4:23); Bennicelli, Wright, High, Maguire, Bennett 2008, Mol. Ther.
  16:458–465; three contemporaneous Phase I trials in 2008 (Bainbridge NEJM
  2008;358:2231-9; Maguire AM; Hauswirth); Spark Therapeutics pivotal Phase III
  with MLMT primary endpoint; FDA approval of voretigene neparvovec-rzyl
  (LUXTURNA) on 2017-12-19, the first FDA-approved gene therapy for a genetic
  disease; long Physiology or Medicine track, never awarded.'
  生理学或医学诺奖轨道课题「双等位 RPE65 莱伯先天性黑矇的体内 AAV
  基因替代治疗：Luxturna（voretigene neparvovec-rzyl）与
  Bennett–High–Maguire 临床转化（2026 生命科学突破奖）。动物模型奠基：
  RPE65 突变瑞典布里犬（Aguirre–Acland–Narfström 1998, Mol. Vis. 4:23）；
  Bennicelli, Wright, High, Maguire, Bennett 2008, Mol. Ther. 16:458–465；
  2008 年三项同期 I 期试验（Bainbridge NEJM 2008;358:2231-9、Maguire AM、
  Hauswirth）；Spark Therapeutics 关键性 III 期、MLMT 主终点；
  voretigene neparvovec-rzyl（LUXTURNA）2017-12-19 获 FDA 批准，为首个
  FDA 批准的遗传病基因治疗；长期生理医学奖轨道、迄今未获奖」初始公开仓库。
- Chinese README.md and aligned English README.en.md.
  中文 README.md 与逐条对齐的英文版 README.en.md。
- Lean 4 open-problem stub Topic.lean (namespace NobelDaily; candidateStatement
  placeholder; `sorry` open goal, NOT proved).
  Lean 4 开放命题存根 Topic.lean（namespace NobelDaily；candidateStatement 占位；
  `sorry` 为开放目标，未完成证明）。
- lakefile.toml (lean_lib NobelDaily), lean-toolchain
  (leanprover/lean4:v4.37.0-rc1), .gitignore, this CHANGELOG.md.
  lakefile.toml（lean_lib NobelDaily）、lean-toolchain
  （leanprover/lean4:v4.37.0-rc1）、.gitignore 与本 CHANGELOG.md。

### Honesty note / 诚实边界

'有望获奖' 是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果；
云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过，`sorry` 不代表已完成证明。
'Nobel-worthy' here is a topic-selection judgment based on public visibility and
influence; it is not a prize prediction and reports no original research. The
cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not
guaranteed, and `sorry` does not mean a proof has been completed.
