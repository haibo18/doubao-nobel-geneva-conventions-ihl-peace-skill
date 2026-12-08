# 国际人道法：1949 年日内瓦四公约及其附加议定书

- 日期 / date: 2026-12-09 04:11 (Asia/Shanghai)
- 学科 / field: Peace（和平）
- 状态 / status: Open — 制度追踪议题，非可证明数学命题 / Open institutional tracking topic, NOT a provable mathematical proposition

## 研究背景

国际人道法（International Humanitarian Law, IHL，又称战争法或武装冲突法）是一套限制武装冲突之残酷性、保护伤病员、海难人员、战俘与平民的条约体系。其书面渊源可追溯至 1863 年在日内瓦成立的"伤兵救护国际委员会"（红十字国际委员会 ICRC 的前身）；1864 年 8 月 22 日，12 个国家签署了第一部《日内瓦公约》，确立战场伤兵与救护人员的中立地位。

1906 年公约得到修订；1929 年又订立专门关于战俘待遇的公约。第二次世界大战结束后，1949 年 8 月 12 日，各国外交会议通过了四部《日内瓦公约》，并于 1950 年生效：

- 第一公约：保护陆地武装部队中的伤病员及军队医务人员；
- 第二公约：保护海上武装部队中的伤病员及海难人员，以及海军医务人员；
- 第三公约：战俘待遇；
- 第四公约：战时平民保护——这是首部专门保护处于敌方控制下平民的国际人道法条约。

1977 年 6 月 8 日，两部附加议定书获通过：议定书 I 适用于国际性武装冲突，议定书 II 适用于非国际性武装冲突（内战）；2005 年 12 月 8 日通过议定书 III，引入"红水晶"（红色水晶）作为又一保护性标志。四部 1949 年公约已获 196 个国家批准或加入；公约的保管国为瑞士，ICRC 受公约授权在武装冲突中保护与救助受难者。

在获奖历史方面，ICRC 曾于 1917 年、1944 年、1963 年三度获得诺贝尔和平奖（1963 年与红十字会与红新月会国际联合会 IFRC 共同获奖）；红十字运动发起人亨利·杜南（Henry Dunant）与弗雷德里克·帕西（Frédéric Passy）共享了 1901 年首届诺贝尔和平奖。需要强调：本课题以公约体系与制度为追踪对象，ICRC 与杜南本人均已获奖，本仓库不预测任何机构或个人再次获奖。

## 待解命题

本课题属于和平/制度评估议题，不对应可被形式化证明的数学命题。开放问题是：日内瓦四公约及其附加议定书所构成的国际人道法框架，在当代武装冲突形态（非国家武装团体、无人机与远程打击、网络战、人道准入受限等）下，其保护效力、监督执行与追责机制面临哪些挑战，公约体系的制度演进与全球遵守程度是否具有诺贝尔和平奖级别所关注的人道价值。

需要说明：本仓库的 `Topic.lean` 仅为与本系列仓库统一结构而保留的占位 stub，不包含可判定命题；其中 `sorry` 标记的是"未作证明/无证明对象"，并非一个尚未完成的数学证明。

## 预期贡献

- 梳理日内瓦四公约与附加议定书的形成脉络、适用对象与缔约国覆盖，作为人道法制度评估的可追溯事实底本。
- 记录 ICRC 等机构在公约起草、监督与保护救助中的角色，为国际人道法研究提供结构化参照。
- 为后续比较其他和平类候选、比对其制度影响与获奖记录提供框架。

## 局限与风险

- 公约的实际效力依赖缔约国遵守与监督执行；违反追责在很多情形下仍受国家管辖与国际司法能力限制。
- 现行公约对非国际性武装冲突的规则相对较弱；当代战争形态（无人机、网络战、非国家武装团体、人道通道封锁）对条文适用提出了新问题，部分争议尚无定论。
- 公约批准数、议定书加入情况与机构职能描述来自公开机构或学术来源，可能随时间更新；引用时应以原始来源为准。
- 本课题不构成对诺贝尔和平奖结果的预测，也不代表原创法学研究或政策结论。

## 关键资料 References

- ICRC 官方历史页（红十字运动起源、1949 四公约与 1977 议定书）: https://www.icrc.org/en/who-we-are/history/
- ICRC blog: What are the Geneva Conventions and their Additional Protocols?（四公约与议定书沿革、各公约保护对象）: https://blogs.icrc.org/ilot/2017/08/13/geneva-conventions-additional-protocols/
- Oxford Public International Law: Geneva Conventions I–IV (1949)（缔约国数、保管国、议定书年份与地位）: https://opil.ouplaw.com/display/10.1093/law:epil/9780199231690/law-9780199231690-e300
- American Red Cross: Summary of the Geneva Conventions of 1949 and Their Additional Protocols（PDF，保护对象与人道法原则概述）: https://www.redcross.org/content/dam/redcross/atg/PDF_s/International_Services/International_Humanitarian_Law/IHL_SummaryGenevaConv.pdf
- NobelPrize.org — Nobel Peace Prize 2026（Navi Pillay，已获奖，作为避让核对）: https://www.nobelprize.org/prizes/peace/2026/press-release/

## 仓库结构

- `README.md`：中文摘要（本文件）。
- `README.en.md`：英文摘要，与中文章节逐条对齐。
- `Topic.lean`：Lean 4 占位 stub（和平/制度议题无可判定数学命题，仅统一结构）。
- `lakefile.toml`：Lake 构建配置，库名 `NobelDaily`。
- `lean-toolchain`：Lean 工具链版本锁定。
- `.gitignore`：忽略 Lean 构建产物。
- `CHANGELOG.md`：版本变更记录（中英双语）。

## 许可 / License

本仓库代码与文档以 Apache-2.0 许可发布；相关条约文本著作权归公约保管国与相关机构所有。

### 诚实边界

「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**。云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明，且本和平/制度议题本身无数学证明对象。
