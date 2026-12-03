# Cinematic Video Master — 电影级视频创作大师

> **Version / 版本：V2.4** · Pure-text skill for Muse built-in video generation (Muse Video) · 纯文本技能，无脚本、无额外依赖
>
> English below each Chinese section. 每节中文之后附英文。

---

## 项目介绍 / Introduction

**Cinematic Video Master（电影级视频创作大师）** is a pure-text skill for Muse built-in video generation. It takes you from prompt to finished film: writing prompts, generating clips, stitching multi-segment long videos, and verifying results frame by frame.

电影级视频创作大师是一个面向 Muse 内置视频生成的纯文本技能，覆盖从提示词到成片的完整闭环：写提示词、生成、长片分段拼接、抽帧验证。

The skill is built on a six-part prompt template and adds four professional modules with stricter creative rules. It makes no face-lock promise and no precise-camera guarantee — what it does offer is a disciplined workflow, honest acceptance criteria, and a clear record of what has actually been validated.

本技能以六段式提示词模板为底本，新增四个专业模块与更严格的创作规范。不承诺锁脸，不保证精确运镜；提供的是严谨的工作流、诚实的验收标准，以及实际验证状态的明确记录。

---

## 四大核心功能 / Four Core Modules

### 1. Ultra-Realistic Portrait Engine V1.5 — 极致超写实人像创作引擎

- **Decision Engine（创作决策引擎）**：先决策技术路线（文生 / 图生），再写提示词；对审美与一致性要求高的任务优先建议图生视频。
- **Cinematic Clean Skin**：三种肤质模式 — Clean Skin（默认）、Natural Skin、Luxury Beauty；禁止塑料皮肤、蜡像感、过度磨皮与人工锐化（不可突破的质量底线）。
- **表演控制分级 Level 1–3**：Level 1 极致真实感（固定机位、仅自然眨眼与轻微呼吸）、Level 2 自然微表情、Level 3 电影叙事。分级属于表演复杂度及风险分级，**不是**视觉真实度等级。
- **情绪真实性 Emotional Realism（V1.5 新增）**：六项能力 — 情绪动机（情境 / 注意对象 / 记忆 / 关系，不直接命令表情）、情绪强度（克制不等于面无表情）、注意力变化（严格第一人称场景须明确镜头视点与互动对象不入镜）、情绪生命周期（产生、发展、峰值、消退、余韵）、肤质时序一致性（全程不凭空增加瑕疵）、提示词完整性检查（生成前核实提示词是否真正继承全部关键约束）。
- **参考图肤质前置验收**：不合格的参考图不得直接进入视频生成；真实人物参考图的身份特征（雀斑、痣、疤痕、胎记、肤色）未经明确授权不得改变或移除。
- **日常创作与专业实验分离**：日常创作为默认流程（简明方案、必要抽帧检查与关键验收）；专业实验仅在用户明确提出时执行（完整 100 分体系、变量控制、归档）。
- **自适应抽帧**：按视频实测时长在 0%、20%、40%、60%、80%、95% 附近抽帧，变化处补充抽帧。

### 2. Cinematic Landscape Engine V1.1 — 电影级风景与航拍大师

- 三级创作模式：Level 1 真实纪录、Level 2 电影美学（默认）、Level 3 视觉史诗。
- 航拍镜头库与地面运镜规范；单个 10 秒镜头默认只用一种主要运镜轨迹。
- 运镜风险分级（低 / 中 / 高）、参考图画幅一致性、运镜提示词优化、模型能力边界说明。
- 视觉美感与指令执行准确性分别评价；静态抽帧不能确认的动态项目标注为待验收。

### 3. Cinematic Camera & Storyboard Engine V1.0 — 电影运镜与分镜大师

- 7 种景别、13 类运镜（严格区分物理机位运动、光学变焦、焦点变化与拍摄视角）。
- Camera Decision Engine（12 步）、电影叙事与构图（180 度轴线、视线匹配、运动方向一致性）。
- 长视频分镜引擎：支持 30 / 60 / 90 / 180 秒及自定义时长规划；每个镜头输出 15 项字段。
- Continuity Bible 跨镜头一致性系统、音乐与剪辑协作（BPM 与节拍点仅在实测时报告）。

### 4. Life Documentary Engine V1.0 — 生活纪实大师

- **六大创作模式**：恋人视角、人间烟火、家庭温情、时代记忆、日常 Vlog、人物故事；短视频优先采用一个核心生活事件。
- **Life Decision Engine**：先识别主要人物、核心行为、环境背景、情感目标与事件因果关系，再选择技术路线、摄影方式与画幅。
- **自然行为与物理交互**：继承人像大师自然表演能力；重点关注步态、多人互动、手部接触、食物、蒸汽、水流。
- **环境真实性**：区分历史事实、合理推断与艺术化重建；未经核实，不声称精确还原真实历史。
- **纪实摄影与年代影像**：手机随拍、第一人称视角、家庭录像、观察式纪录片；区分模拟磁带录像、数字录像、电影胶片与现代手机摄影，1990 年代家庭录像优先 4:3 及适度模拟录像质感。
- **专属肤质审美**：所有人物统一默认 Clean Skin，禁止主动推荐或自动切换 Natural Skin。
- **环境原声**：默认不添加背景音乐；音频能力未验证时必须说明，不得承诺一定生成。

### Module collaboration / 模块协作

When portrait, landscape, camera and life documentary work appear together, the main module is chosen by the user's primary creative goal; the others assist. Each module is accepted with its own system — scores are never mixed.

人像、风景、运镜、生活纪实同时出现时，按用户主要创作目标选择主模块，其余为辅助；四个模块的验收体系不同，不得混用分数。

---

## 项目目录结构 / Directory Structure

```
cinematic-video-master/
├── README.md                        # 本文件 / this file
├── LICENSE                          # MIT License (original project, retained)
├── SKILL.md                         # 主技能：调用入口、调度规则、公共工作流、交付标准
├── CHANGELOG.md                     # 版本历史与验证状态
├── INSTALL-NOTES.md                 # 安装说明与审查结论
├── .gitignore
└── references/
    ├── ultra-realistic-portrait.md      # 人像模块 V1.5 Emotional Realism Edition
    ├── cinematic-landscape.md           # 风景模块 V1.1
    ├── cinematic-camera-storyboard.md   # 运镜模块 V1.0
    ├── life-documentary.md              # 生活纪实模块 V1.0
    ├── prompt-template.md               # 六段式提示词模板与各模块约束
    ├── consistency.md                   # 人物一致性说明
    ├── model-notes.md                   # 模型能力边界说明
    └── stitch-workflow.md               # 多段拼接工作流
```

Not included in this release: experiment records (`cases/`), local backups (`backups/`), generated images / videos / audio, and reference photos.

本发布包不包含：实验记录（`cases/`）、本地备份（`backups/`）、生成的图片 / 视频 / 音频、参考照片。

---

## 安装方法 / Installation

### Muse（推荐 / recommended）

1. Clone or download this repository.
2. Copy the `cinematic-video-master` folder into your custom skills directory, e.g. your custom-skills directory (the location varies by installation — use the custom-skills location your Muse setup reads).
3. No scripts to install, no dependencies to add, no configuration needed. The skill is pure text.
4. Restart or reload skills if your setup requires it, then say one of the Chinese quick commands below.

### 通用说明 / General notes

- 本技能为纯文本文件，不安装、不执行任何第三方脚本，不调用任何外部服务。
- 视频生成、拼接与抽帧由 Muse 已有的本地工具执行，能力与额度取决于你的 Muse 环境与订阅。
- This skill is pure text: no scripts, no dependencies, no external services. Video generation itself depends on your Muse environment and plan.

---

## 中文快捷调用口令 / Chinese Quick Commands

You do not need to remember English module names or version numbers. Just say:

不需要记忆英文模块名与版本号，直接说：

| 口令 / Command | 调用模块 / Module |
|---|---|
| 启动人像大师 | Ultra-Realistic Portrait Engine V1.5 |
| 启动人像大师，自然肤质 | 人像模块 · Natural Skin |
| 启动人像大师，高级精致肤质 | 人像模块 · Luxury Beauty |
| 启动风景大师 | Cinematic Landscape Engine V1.1 |
| 启动运镜大师 | Cinematic Camera & Storyboard Engine V1.0 |
| 启动生活纪实大师 | Life Documentary Engine V1.0 |

---

## 自然语言调用示例 / Natural-Language Examples

The skill also triggers on plain natural language — the same as the quick commands above. 以下说法同样自动调用对应模块：

**人像 / Portrait**

- 帮我制作一段超写实人像视频
- 做一段超写实人像视频 / 帮我做个人像特写视频
- 帮我用这张照片做一段人像视频（有参考图时）

**风景 / Landscape**

- 帮我制作一段电影级风景视频
- 帮我制作一段超写实航拍视频
- 帮我用这张风景照片制作视频

**运镜与分镜 / Camera & Storyboard**

- 帮我设计电影级运镜
- 帮我制作电影分镜
- 帮我规划一段 30 秒电影视频
- 帮我设计多个镜头的衔接方案

**生活纪实 / Life Documentary**

- 帮我制作一段生活纪实视频
- 帮我记录一段真实生活瞬间 / 帮我拍一段人间烟火
- 帮我制作一段家庭温情视频 / 帮我还原一段童年记忆
- 帮我做一段日常 Vlog / 帮我讲一个普通人的生活故事

**典型工作流 / Typical workflow**

1. 说出你的创作需求（时长、画幅、参考图、表情与动作等）。
2. 收到简明创作方案与可执行提示词，确认后再生成。
3. 生成后抽帧检查，确认哪些符合提示词、哪些偏离，并交你终验音频、口型与动态细节。

---

## 使用注意事项 / Notes

- **确认后生成**：未经你明确确认，不生成视频、不调用付费 API、不消耗视频生成额度。
- **不自动重新生成**：一次生成后无论结果是否理想，都不自动重新生成；重新生成须经你明确确认。
- **不覆盖原始素材**：不得覆盖、删除或替换你提供的原始参考图、原始视频文件和已交付成片；新版本另存新文件。
- **参考图文件名**：只传 ASCII 文件名；传图前先确认文件存在。
- **单条时长**：单条约 10 秒是当前工具的上限；更长成片走分段拼接方案。
- **成本控制**：同一问题连续两次实验未改善时，优先重新评估技术路线，不盲目重复生成。
- **不编造**：没验证过的画面 / 声音细节就说没验证过；静态抽帧不能冒充完整动态验收。
- **Confirm before generating**; no automatic regeneration; never overwrite originals; one clip is about 10 seconds — longer films are stitched from segments.

---

## 已知模型能力局限 / Known Model Limitations

Please read before use — these are limits of the underlying video model, not of this skill. 使用前请了解，这些是底层视频模型的能力边界，不是本技能的缺陷：

- **不承诺锁脸**：不保证参考图细节全部保留，跨段、跨动作时人物、服装、场景可能漂移或跳变。
- **不保证精确运镜**：随机种子不可控；固定航向向前推进、构图保持等精确运镜要求在实验中未充分实现。
- **自然眨眼可能出现持续闭眼**：Level 1 仅允许自然眨眼，但实测中多次出现约 1–1.5 秒的持续闭眼（见实战验证状态）。这是当前模型待解决的控制局限，**不得宣称已经解决**。
- **时长不可保证**：5 秒短镜头单次生成成功过，但时长仍不可保证；不得宣称 5 秒一定比 10 秒稳定。
- **无自动音频分析**：BPM、节拍点与音乐时间节点只有在工具实际支持并成功读取时才能报告实测值，否则须标注为人工提供或估算。
- **AI 艺术化地理场景不得作为真实地理还原证据**。

---

## 实战验证状态 / Validation Status

Honest status as of 2026-12-03. Single-sample results are never presented as general rules. 以下为截至 2026-12-03 的如实状态，单样本结果不推广为普遍规律：

| 模块 / Module | 版本 | 状态 / Status |
|---|---|---|
| Ultra-Realistic Portrait Engine | V1.5 Emotional Realism Edition | **暂不冻结，等待实战验证**。Level 2 为普通人像、青春爱情、生活化人像、婚礼人物特写的优先模式；Clean Skin 已完成初步实战验证（参考图 + 10 秒视频 + 5 秒视频）；Natural Skin 与 Luxury Beauty **尚未实测**；首次 V1.4 日常创作（雨后清晨窗边，Level 2）笑容递进达成，结尾约 1.5 秒闭眼笑；自然眨眼仍可能出现持续闭眼，列为当前模型待解决的控制局限。情绪真实性六项能力已有初步正向案例（EXP-EMOTION-001/002/003B/004），非严格对照验证；肤质时序一致性与严格第一人称视角不保证每次生成成功。 |
| Cinematic Landscape Engine | V1.1 | **阶段性可用、暂时冻结**。已完成两次正式实验（EXP-001、EXP-002），两次均未充分实现预期的固定航向向前推进及构图保持要求；**精确运镜控制尚未通过实战验收**。 |
| Cinematic Camera & Storyboard Engine | V1.0 | **尚未经过正式实战验证**。全部规则属于创作策略与初步工程建议，不得表述为已验证的模型性能结论。 |
| Life Documentary Engine | V1.0 | **初步实战验证通过，暂不冻结，不宣称全部能力已经稳定**。首次正式实战 EXP-LIFE-006（初恋雨夜，恋人视角模式）画面验收通过，用户主观评分 95/100；音频及连续动态尚未完成独立验收；其余五种模式尚未实战验证；原生音频能力未验证，不得承诺。 |

---

## 原始项目来源及作者致谢 / Origin & Credits

- **底本 / Base project**：[masonmosen/muse-video-prompt-skill](https://github.com/masonmosen/muse-video-prompt-skill) — 作者 / author **Mason Mosen**，MIT 协议。
- 本技能以该项目为底本独立开发：保留其六段式提示词模板、镜头语言、多段规划与质量检查流程，删除默认台湾腔对白设置与已过时的地区限制说明，并新增上述四个专业模块。
- 衷心感谢 Mason Mosen 的开源工作。没有他的底本，就没有这个技能。
- The original project is kept intact separately and is not modified by this skill. This skill is an independent derivative built on top of it.

## 开源许可证说明 / License

- 本项目采用 **MIT License**，许可证全文见 [`LICENSE`](LICENSE)。
- `LICENSE` 为原始项目（masonmosen/muse-video-prompt-skill）的 MIT 协议原文，完整保留原作者版权声明：**Copyright (c) 2026 Mason Mosen**。
- 根据 MIT 协议要求，上述版权声明与许可声明须包含在所有副本或实质性部分中。本技能的衍生内容同样遵循 MIT 协议。
- This project is licensed under the **MIT License** — see [`LICENSE`](LICENSE). The license file is the original project's MIT license, retained verbatim with its copyright notice.

---

## 发布包说明 / Release Notes

- 本发布包为 V2.4 的整理副本，原始使用中的 Skill 未被修改，核心创作规则未被改动。
- 已清理：本地绝对路径、个人媒体文件名与哈希、废纸篓 ID、与个人使用相关的记录；实验记录（`cases/`）、本地备份、历史视频与参考图片均未包含。
- 模块文件中的 `cases/` 目录引用为实验归档约定；具体历史案例文件未包含在本发布包中。
- This release package is a cleaned copy of V2.4. The live skill was not modified and no core creative rules were changed.
