# 安装说明（cinematic-video-master V2.4）

> V2.4（2026-12-03）：人像引擎情绪真实性专项升级。主技能 V2.3 → V2.4，人像模块 Ultra-Realistic Portrait Engine V1.4 → V1.5 Emotional Realism Edition，增量整合六项情绪真实性能力（情绪动机、情绪强度、注意力变化、情绪生命周期、肤质时序一致性、提示词完整性检查），不增加第五大引擎；Level 1/2/3 表演分级与 Clean Skin 体系保留，V1.5 暂不冻结，等待实战验证；生活纪实模块 V1.0 核心逻辑不变，仅通过通用执行机制继承适用能力；风景模块 V1.1、运镜模块 V1.0 保持原样，核心文件未修改；婚礼导演模块在 V2.0 已移除，本版本不存在。本次经用户明确授权（正式结束情绪真实性专项预研：EXP-EMOTION-004 视觉初步验收通过，接受合理的轻微眉部变化及窗外自然街景流动，不再重新生成；授权开发 V2.4）。人像模块新增第 21 节情绪真实性与第 22 节升级记录；生活纪实模块新增第 16 节继承说明；`references/prompt-template.md` 新增人像情绪真实性约束模板与提示词完整性检查一节；主 SKILL.md、CHANGELOG.md、发布包 README.md 同步更新。备份见 （local backup, not included in this release）（146 个文件，文件清单与关键文件哈希均已核实一致）。本次升级仅修改本技能目录下的纯文本文件，未修改风景模块、运镜模块核心文件，未修改原版 `muse-video-prompt-skill`，未修改已归档实验结果，未安装脚本或依赖，未生成图片、视频或音乐，未消耗额度，未调用外部服务。全部历史实验和原始素材均保留。本次为纯文本升级，不得宣称已经提升实际视频生成质量。详见 `CHANGELOG.md` V2.4。

> V2.3（2026-12-03）：生活纪实模块初步实战验证与正式版升级。主技能 V2.3-dev → V2.3，生活纪实模块 Life Documentary Engine V1.0 标记为初步实战验证通过（EXP-LIFE-006 初恋雨夜，恋人视角模式，用户主观评分 95/100），暂不冻结，不宣称全部能力已经稳定；人像模块 V1.4、风景模块 V1.1、运镜模块 V1.0 保持原样，核心文件未修改；婚礼导演模块在 V2.0 已移除，本版本不存在。新增实验记录 实验记录（未包含在本发布包中）；生活纪实模块文件头状态、第 14 节更新，新增第 15 节初步实战验证记录；主 SKILL.md 版本、前言、生活纪实模块执行要点第 12 条、模块协作状态、版本记录同步更新。备份见 （local backup, not included in this release）（技能自动发现范围之外）。本次升级仅修改本技能目录下的纯文本文件，未修改人像、风景、运镜模块核心文件，未修改原版 `muse-video-prompt-skill`，未修改已归档实验结果，未安装脚本或依赖，未生成图片、视频或音乐，未消耗额度，未调用外部服务。全部历史实验和原始素材均保留。本次为纯文本升级，不得宣称已经提升实际视频生成质量。详见 `CHANGELOG.md` V2.3。

> V2.3-dev（2026-12-03）：新增第四个专业模块 Life Documentary Engine V1.0（生活纪实大师）。主技能 V2.2 → V2.3-dev，人像模块 V1.4、风景模块 V1.1、运镜模块 V1.0 保持原样，核心文件未修改；婚礼导演模块在 V2.0 已移除，本版本不存在。新增模块文件 `references/life-documentary.md`（六大创作模式、Life Decision Engine、自然行为与物理交互、环境真实性、纪实摄影、年代影像、环境原声、Clean Skin 审美、提示词效率、实验经验沉淀、质量验收与安全、模块调用关系）；主 SKILL.md 增加“启动生活纪实大师”快捷口令及自然语言触发、生活纪实模块调用规则与执行要点、模块协作、Workflow 与 Output Contract 的生活纪实验收要求；`references/prompt-template.md` 新增生活纪实提示词 V1.0 一节。备份见 （local backup, not included in this release）（技能自动发现范围之外）。本次开发仅修改本技能目录下的纯文本文件，未修改人像、风景、运镜模块核心文件，未修改原版 `muse-video-prompt-skill`，未修改已归档实验结果，未安装脚本或依赖，未生成图片、视频或音乐，未消耗额度，未调用外部服务。全部历史实验和原始素材均保留。V1.0 暂不冻结，等待实战验证。本次为纯文本开发，不得宣称已经提升实际视频生成质量。详见 `CHANGELOG.md` V2.3-dev。

> V2.2（2026-12-03）：人像引擎专项升级。主技能 V2.1 → V2.2，人像模块 Ultra-Realistic Portrait Engine V1.3 Efficiency Edition → V1.4 Natural Performance Edition；风景模块 V1.1、运镜模块 V1.0 保持原样，核心文件未修改；婚礼导演模块在 V2.0 已移除，本版本不存在。本次经用户明确授权解除人像模块 V1.3 阶段性冻结，仅修改本次升级涉及的内容：重构表演机制（Level 1 Strict Control、Level 2 Natural Performance、Level 3 Cinematic Performance，Level 2 为普通人像优先模式）、新增表演提示词设计（正向导演语言，移除五项默认限制词）、日常工作流程优化。备份见 （local backup, not included in this release）（技能自动发现范围之外）。本次升级仅修改本技能目录下的纯文本文件，未修改风景模块、运镜模块核心文件，未修改原版 `muse-video-prompt-skill`，未修改已归档实验结果，未安装脚本或依赖，未生成图片、视频或音乐，未消耗额度，未调用外部服务。全部历史实验和原始素材均保留。V1.4 暂不冻结，等待实战验证。本次为纯文本升级，不得宣称已经提升实际视频生成质量。详见 `CHANGELOG.md` V2.2。

> V2.1（2026-12-03）：人像模块效率优化。主技能 V2.0 → V2.1，人像模块 Ultra-Realistic Portrait Engine V1.2 → V1.3 Efficiency Edition；风景模块 V1.1、运镜模块 V1.0 保持原样，核心文件未修改。本次经用户明确授权解除人像模块 V1.2 阶段性冻结，仅修改七项优化指定内容：简化需求确认、分离视觉真实度与表演复杂度、按所选肤质模式验收、真实人物参考图验收修正、区分日常创作与专业实验流程、自适应抽帧、精简主 Skill。`references/prompt-template.md` 人像条目因与本次升级存在版本与默认肤质表述冲突而同步修正（人像摄影与肤质约束标题 V1.2 → V1.3，真实人物默认保留身份特征与真实肤质）。备份见 （local backup, not included in this release）（技能自动发现范围之外）。本次优化仅修改本技能目录下的纯文本文件，未修改风景模块、运镜模块核心文件，未修改原版 `muse-video-prompt-skill`，未修改已归档实验结果，未安装脚本或依赖，未生成图片、视频或音乐，未消耗额度，未调用外部服务。全部历史实验和原始素材均保留。本次为纯文本优化，不得宣称已经提升实际视频生成质量。详见 `CHANGELOG.md` V2.1。

> V1.3 阶段性冻结（2026-12-03）：人像模块 Ultra-Realistic Portrait Engine V1.3 Efficiency Edition 已标记为阶段性冻结、可投入日常创作。首次 V1.3 日常创作（青春甜美人像）画面质量与人物审美通过，Level 1 因两次持续闭眼未通过，用户接受结果、不重新生成；自然眨眼仍可能出现持续闭眼，列为当前模型待解决的控制局限，不得宣称已经解决。今后以实际创作为主，仅在出现明确且具有改进价值的问题时考虑解除冻结并针对性升级。详见模块第 19 节及 `CHANGELOG.md` V1.3 阶段性冻结记录。
> V2.0（2026-12-03）：结构精简与重构，只保留三个核心模块：人像模块 Ultra-Realistic Portrait Engine V1.2、风景模块 Cinematic Landscape Engine V1.1、运镜模块 Cinematic Camera & Storyboard Engine V1.0；三个模块文件未修改。彻底移除 Wedding Director Engine V1.0：删除 `references/wedding-director.md`，清理主 SKILL.md、`references/prompt-template.md` 及本文件中的婚礼导演注册信息与引用；music-video-director.md 与 quality-control.md 经检查不存在。备份见 （local backup, not included in this release）（技能自动发现范围之外）。本次精简仅修改本技能目录下的纯文本文件，未修改三个核心模块文件，未修改原版 `muse-video-prompt-skill`，未安装脚本或依赖，未生成图片、视频或音乐，未消耗额度，未调用外部服务。全部历史实验和原始素材均保留，`cases/wedding-exp001/` 作为历史档案原样保留。详见 `CHANGELOG.md` V2.0。


> V1.2 阶段性冻结（2026-12-02）：人像模块 Ultra-Realistic Portrait Engine V1.2 已标记为阶段性冻结、可投入实际创作。Clean Skin 已完成初步实战验证；Natural Skin 及 Luxury Beauty 尚未实测；5 秒视频生成单次成功，但时长仍不可保证；5 秒短镜头可作为优先尝试的制作策略，不得宣称一定比 10 秒稳定；保留全部历史实验及勘误记录；不修改现有核心生成规则。详见 `CHANGELOG.md` V1.2 阶段性冻结记录。**该冻结已于 2026-12-03 由用户明确授权解除，人像模块升级为 V1.3 Efficiency Edition，见模块第 18 节；V1.3 冻结亦于同日由用户明确授权解除，升级为 V1.4 Natural Performance Edition，见模块第 20 节；V1.4 亦于同日由用户明确授权升级为 V1.5 Emotional Realism Edition，见模块第 22 节。**

> V1.5-dev（2026-12-02）：纯文本升级，人像模块 Ultra-Realistic Portrait Engine V1.1 → V1.2，新增 Cinematic Clean Skin 用户专属审美模块：三肤质模式（Clean Skin 默认、Natural Skin、Luxury Beauty）、不可突破的质量底线（禁止塑料皮肤、蜡像感、过度磨皮、人工锐化）、参考图肤质前置验收、独立审美否决、100 分评分拆分与扣分规则、Clean Skin EXP-001 A/B 两阶段对照实验方案。备份见 （local backup, not included in this release）（技能自动发现范围之外）。本次升级仅修改本技能目录下的纯文本文件，未修改风景模块 V1.1 与运镜模块 V1.0，未修改原版 `muse-video-prompt-skill`，未安装脚本或依赖，未生成图片或视频，未消耗额度，未调用外部服务。全部历史实验和原始素材均保留。V1.2 在 V1.5-dev 升级时暂不冻结，后于同日经 EXP-001-A、EXP-001-B、EXP-002 验收后标记为阶段性冻结。详见 `CHANGELOG.md` V1.5-dev 及 V1.2 阶段性冻结记录。

> V1.4-dev（2026-12-02）：纯文本开发，新增第三个专业模块 Cinematic Camera & Storyboard Engine V1.0（电影运镜与分镜大师），中文快捷口令“启动运镜大师”。备份见 （local backup, not included in this release）（技能自动发现范围之外）。本次开发仅修改本技能目录下的纯文本文件，未修改已冻结的人像模块 Ultra-Realistic Portrait Engine V1.1 与风景模块 Cinematic Landscape Engine V1.1 的核心模块文件，未修改原版 `muse-video-prompt-skill`，未安装脚本或依赖，未生成图片或视频，未消耗额度，未调用外部服务。全部历史实验和原始素材均保留。详见 `CHANGELOG.md` V1.4-dev。

> V1.3-dev（2026-12-02）：纯文本升级，风景模块 Cinematic Landscape Engine V1.0 → V1.1，依据 Landscape EXP-001 与 EXP-002 的实验结果升级，新增运镜风险控制机制、参考图画幅一致性、运镜提示词优化、模型能力边界与实验限制、质量验收补充、成本控制。备份见 （local backup, not included in this release）（技能自动发现范围之外）。本次升级仅修改本技能目录下的纯文本文件，未修改已冻结的人像模块 Ultra-Realistic Portrait Engine V1.1，未修改原版 `muse-video-prompt-skill`，未安装脚本或依赖，未生成图片或视频，未消耗额度。两次实验的原始记录保留在 `cases/`，未修改。详见 `CHANGELOG.md` V1.3-dev。

> V1.2-dev（2026-12-02）：纯文本升级，新增第二个专业模块 Cinematic Landscape Engine V1.0（电影级风景与航拍大师），中文快捷口令“启动风景大师”。备份见 （local backup, not included in this release）（技能自动发现范围之外）。本次升级仅修改本技能目录下的纯文本文件，未修改已冻结的人像模块 Ultra-Realistic Portrait Engine V1.1，未修改原版 `muse-video-prompt-skill`，未安装脚本或依赖，未生成视频，未消耗额度。详见 `CHANGELOG.md` V1.2-dev。

> V1.1-dev（2026-12-02）：纯文本升级，备份见 `backups/v1.0-dev-2026-12-02/`。本次升级仅修改本技能目录下的纯文本文件，未修改原版 `muse-video-prompt-skill`，未安装脚本或依赖，未生成视频，未消耗额度。详见 `CHANGELOG.md` V1.1-dev。

> 本文件由 muse-video-prompt-skill 的安装说明复制而来，仅用于记录底本来源与审查结论。本技能为独立开发目录，详见 CHANGELOG.md。原版技能完整保留在 https://github.com/masonmosen/muse-video-prompt-skill。

# 安装说明（纯文本、最小权限改编版）

- 来源：https://github.com/masonmosen/muse-video-prompt-skill
- 原作者：Mason Mosen，MIT 协议，见 LICENSE。
- 安装方式：从 GitHub 网页读取原始纯文本文件，逐项审查后，用文字写入本目录。未使用之前未通过安全检查的临时仓库副本，未复制、未运行任何第三方脚本，未安装额外依赖，未调用付费 API，未消耗视频生成额度。
- 未安装的文件：bin/extract_frames.py（第三方脚本，已省略；抽帧改为手工进行）、references/dialogue.md（内含默认台湾腔对白，已删除；语言、口音按具体创作要求决定）、references/integration.md 与 references/cases/（依赖未安装的其他技能与案例库，已省略，不影响本技能使用）。
- 改编点：默认简体中文交流，视频提示词默认英文；删除默认台湾腔对白；删除已过时的地区限制说明，保留必要的兼容性提醒；验证步骤去掉脚本调用，改为手工抽帧。
- 逐项审查结论：SKILL.md、prompt-template.md、model-notes.md、consistency.md、stitch-workflow.md 均为纯文本工作流说明，未发现恶意提示词、隐蔽指令、外部数据传输、敏感信息读取或未经授权的工具调用。文件中提到的视频生成、接续标识、拼接与抽帧，均由用户确认后、通过 Muse 已有的本地工具执行，不引入新权限。
- 保留内容：六段式提示词结构、电影级镜头语言、多段视频规划、人物一致性控制、质量检查流程。
