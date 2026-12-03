# 六段式提示词模板

> 写完后给用户定稿，定稿原样传入视频生成工具。默认用简体中文与用户交流，视频生成提示词默认用英文。

## 通用模板

```
[时长/画幅] [一句话场景]

人物：年龄 / 性别 / 外貌特征 / 服装 / 发型（精确到颜色款式）
场景：地点 / 时间 / 光线 / 氛围

剧情/节拍（带时间轴）：
  0-2秒：...
  2-5秒：...

镜头语言：机位 / 运镜 / 景别 / 手持或稳定 / 禁止的运镜

声音：环境音 / 拟音 / 台词（注明）
对白语言：按具体创作要求决定；无对白则删

参考图说明：（只参考人物/服装/场景中的哪部分；文件名须为 ASCII）

限制：不要……（逐条列出禁止项：穿模、变形、磨皮、特定内容等）
```

## 变体模板

### POV 生活流

- 开头声明：全程严格第一人称，镜头就是（男友/朋友）的眼睛，本人绝不入镜，只允许手或前臂偶尔出现在画面边缘。
- 如需“本人禁入镜”，写成强约束并单独成段，弱约束会被模型忽略。

### 口播 talking-head

- 人物正对镜头、视线看镜头；注明“非自拍，画面中不出现相机/手机”。
- 台词用引号标出，注明语气、尾音、口型同步要求。

### 多段长片（>10 秒）

- 每段一个独立提示词，段首声明：本段为 30 秒短片的第 N 段（X-Y 秒），延续上一段的同一人物/场景/光线/质感，人物服装发型面容严格保持一致。
- 每段只写本段的 2-3 个镜头，不写全片。
- 生成时用上一段的接续标识接续。

## 写作纪律

- 人物描述在全片各段逐字复用，改写是变脸第一诱因。
- 时间轴按 10 秒一段写，不要写 15/30 秒的长轴（模型会压缩）。
- 限制清单宁多勿少；失败过的项（穿模、入镜、磨皮）显式列入。

## 风景摄影约束（V1.3-dev，见 `references/cinematic-landscape.md` 第 2、9、10、11 节）

- 拒绝游戏画面感、塑料质感、过度饱和、过度锐化、虚假 HDR 及廉价特效。
- 默认不添加电影颗粒、人工光晕和过度锐化；需要时须由用户明确要求。
- 不使用 720p、4K、8K 等分辨率描述作为真实感保证；分辨率描述仅属于视觉引导，不代表实际输出规格。
- 未经核实的地理细节不得冒充事实；真实地点还原须以可靠信息和参考图为准，虚构风景须明确标注。AI 生成的艺术化地理场景不得作为真实地理还原证据。
- 单个 10 秒镜头默认采用一种主要运镜轨迹，不得堆叠多种大幅运镜。
- 风景提示词中“人物”一段改为“主体”一段：主要视觉主体 / 地貌 / 植被 / 水文 / 建筑 / 光线 / 氛围，其余六段式结构不变。
- 参考图画幅一致性：优先使用与目标视频画幅一致的参考图；9:16 视频优先使用 9:16 参考图，16:9 视频优先使用 16:9 参考图。画幅不一致时，优先建议预先裁切并确认构图，不将裁切过程完全交给视频模型；预先裁切须另存新文件，不得覆盖原始参考图。
- 运镜风险分级：固定机位与自然环境微动为低风险，缓慢推进、横向滑行、拉远、升高揭示为中风险，环绕飞行和复合运镜为高风险；分级属于初步工程经验，并非经过全面实测的模型性能结论。
- 运镜提示词优化：优先采用简洁、明确、无冲突的物理运动描述，避免重复堆叠同一动作；时间轴改为 0-10 秒单一段落时，运镜本身只在镜头语言一节出现一次。不得宣称精简提示词一定能够改善运镜。
- 质量验收：视觉美感与指令执行准确性分别评价；静态抽帧不能确认的动态项目必须标注为待验收，不得编造评分，不得计入已确认得分。

## 运镜与分镜摄影约束（V1.4-dev，见 `references/cinematic-camera-storyboard.md` 第 1-3、5-10 节）

- 镜头服务于叙事、情绪和视觉表达，而不是单纯炫技；复杂运镜不代表高级摄影。
- 景别七种：大远景、远景、全景、中景、中近景、特写、极致特写；单个 10 秒镜头默认只使用一种主要景别。
- 运镜十三类：固定机位、推镜头、拉镜头、横向移动、跟拍、摇镜头、俯仰镜头、升降镜头、环绕镜头、光学变焦、焦点转换、第一人称视角、无人机航拍；单个 10 秒镜头默认只使用一种主要机位运动，复合运镜属于高风险。
- 明确区分物理机位运动、光学变焦、焦点变化和拍摄视角，不得混为一谈；推镜头不得写成 `zoom in`，横向移动不得写成摇镜头，俯仰不得写成升降。
- 运镜风险分级：固定机位与自然环境微动为低风险，缓慢推进、横向滑行、拉远、升高揭示、摇镜头、俯仰镜头、光学变焦为中风险，环绕飞行、复合运镜、焦点转换、第一人称视角、无人机航拍中的大幅复合运动为高风险；分级属于初步工程建议，并非经过全面实测的模型性能结论。
- 长视频分镜：支持 30、60、90、180 秒及自定义时长规划；当前单次生成按实际工具支持的时长上限执行，单条约 10 秒，不得将长视频规划冒充一次性长视频生成能力；区分生成素材时长与最终剪辑使用时长；默认先完成完整分镜方案，经用户确认后再逐个生成，不自动批量消耗额度。
- 跨镜头一致性：建立 Continuity Bible，记录人物面部特征、发型、服装、道具、环境、时间、天气、光线方向、色彩基调、空间方向及关键动作；优先复用经过确认的参考素材；不得承诺人物或场景绝对一致。
- 音乐与剪辑：只有工具实际支持音频分析并成功读取时，才能报告实测 BPM、节拍点和音乐时间节点，否则明确标注为人工提供或估算信息；不得声称已经自动操作剪映或完成实际剪辑，除非真实执行并验证。
- 质量验收：视觉美感与指令执行准确性分别评价，视觉美感不能抵消核心指令执行失败；单镜头不适用的项目标注 N/A 并报告实际适用满分；静态抽帧不能确认的动态项目必须标注为待验收，不得编造评分，不得计入已确认得分。
- 不得承诺底层视频模型能够精确执行所有运镜指令，不得宣称本技能能保证精确运镜。

## 人像摄影约束（V1.3，见 `references/ultra-realistic-portrait.md` 第 6.1、12-14 节）

- 不使用 720p、4K、8K 等分辨率描述作为真实感保证；分辨率描述仅属于视觉引导，不代表实际输出规格。
- 超写实人像默认不添加电影颗粒、人工光晕和过度锐化；需要时须由用户明确要求。
- 景深按构图选择，优先保证重要五官清晰，不机械地使用 f/1.8。
- 皮肤真实感优先于滤镜效果。
- 不可突破的质量底线：禁止塑料皮肤、蜡像感、过度磨皮和人工锐化；不得因 Clean Skin 优先级而失效。

## 人像肤质约束（V1.3，见 `references/ultra-realistic-portrait.md` 第 12-13 节）

- 三种肤质模式：Clean Skin（AI 生成人物默认）、Natural Skin、Luxury Beauty；真实人物参考图默认保留原有身份特征和真实肤质，不按 Clean Skin 标准判定原有特征；同一部片子中途不换模式，模式须写进提示词和案例记录。
- 参考图生成与视频生成分开写皮肤提示词，不机械堆砌限制词。
- 参考图生成（Clean Skin）：`Clear, luminous, even-toned complexion, naturally fair skin, refined delicate skin texture, subtle realistic pores, clean and blemish-free skin, fresh natural makeup, soft translucent skin glow, cinematic beauty portrait, realistic human skin without excessive retouching.` 限制词：`No freckles, no dark spots, no acne, no acne scars, no hyperpigmentation, no enlarged pores, no uneven skin tone, no plastic skin, no waxy skin, no excessive smoothing.`
- 视频生成（Clean Skin）：`Maintain clear, luminous, even-toned skin throughout the shot, subtle realistic skin texture, natural soft skin glow, fresh natural makeup, cinematic beauty portrait.` 限制词：`No new freckles, no new dark spots, no new blemishes appearing during movement or expression changes, no uneven skin tone, no plastic skin, no waxy skin, no excessive smoothing, no artificial sharpening.`
- Natural Skin：保留自然毛孔、肤色变化和轻微不对称，天然小瑕疵不主动去掉；Luxury Beauty：高级时尚大片感，更精致、更透亮、妆感更完整，但仍受质量底线约束。
- 真实人物参考图的雀斑、痣、疤痕、胎记、肤色等身份特征，未经用户明确授权不得改变或移除。
- 参考图肤质前置验收不通过的，不得直接进入视频生成，须先向用户申请修正；修正版另存新文件，不覆盖原参考图。真实人物原有特征不符合 Clean Skin 审美不构成不通过，新增异常瑕疵仍按模块第 14 节处理。

## 人像表演提示词（V1.4，见 `references/ultra-realistic-portrait.md` 第 8.1、8.2 节）

- 优先使用正向、整体性的电影导演语言引导表演状态，不逐项控制面部肌肉。
- 推荐表演语言：`Natural, relaxed and emotionally believable performance, subtle organic facial expressions, expressive eyes, spontaneous micro-expressions, anatomically natural facial movement, authentic human presence, effortless cinematic realism.`
- 不再将 `No teeth showing`、`No mouth opening`、`No smile change`、`No head turn`、`No facial expression change` 作为普通人像的默认限制词；仅在用户明确要求或具体镜头确实需要时使用。
- 表演等级：Level 1 Strict Control（静态感肖像、精准身份控制、低动态场景）、Level 2 Natural Performance（普通人像、青春爱情、生活化人像、婚礼人物特写的优先模式）、Level 3 Cinematic Performance（电影叙事、音乐 MV、情绪变化、复杂人物表演）；三级模式代表表演复杂度与生成风险，不代表画质或真实度等级。
- 避免重复、矛盾、过度细化的限制词；保留必要的身份一致性、人体结构、肤质和视觉质量约束；不通过强烈、含义模糊的情绪词诱发与场景不符的哭泣、痛苦或夸张表情。

## 人像情绪真实性约束模板与提示词完整性检查（V1.5，见 `references/ultra-realistic-portrait.md` 第 21 节）

- 两段约束文本按场景需要选用，不堆叠进每次提示词；不用时不写。
- 肤质时序一致性（Temporal Skin Consistency）：`Temporal Skin Consistency: Preserve the original clean, clear and even-toned complexion from the reference image consistently throughout the entire video, including during smiling, laughing and head movement. Maintain the original skin details and identity. Natural subtle facial flushing is allowed, but do not introduce new freckles, red spots, acne, pigmentation, blemishes or artificial skin imperfections. Preserve realistic delicate skin texture without excessive smoothing.`
- 严格第一人称视角（Strict First-Person POV）：`Strict First-Person POV: The camera represents her boyfriend's point of view. Her boyfriend remains completely off-camera throughout the entire video. Only the woman is visible as the foreground subject.`（互动对象不是男友时，替换对应身份；“仅被摄人物为前景主体”不可省略。）
- 提示词完整性检查（生成前逐项核对，任一项不通过先修正提示词再生成）：
  1. 用户明确要求是否全部写入提示词（场景、人物、时长、画幅、表演等级、肤质、音频）？
  2. 表演等级与提示词动作是否一致（Level 1 不混入 Level 3 动作；用户明确要求的动作优先）？
  3. 参考图一致性：是否以参考图为唯一视觉依据，人物特征是否未被重新设计？
  4. 视角：严格第一人称场景是否明确写出“镜头即互动对象视点”与“互动对象完全不入镜”？
  5. 运镜：机位运动是否与方案一致（固定机位/推拉/跟拍），是否只用一种主要机位运动？
  6. 肤质：Clean Skin 描述与 Temporal Skin Consistency 约束是否写入（人物场景）？
  7. 情绪：动机是否为内在原因（情境/注意对象/记忆/关系），而非直接命令表情？情绪强度与弧线是否与场景匹配？
  8. 音频：环境音/无背景音乐是否写明？
- 检查须简洁高效：只补写当前场景真正需要的约束，不把全部模块规则机械堆入每次生成提示词；不导致提示词无意义膨胀。

## 生活纪实提示词（V1.0，见 `references/life-documentary.md` 第 2-10 节）

- 先按模块第 3 节 Life Decision Engine 决策：核心生活事件（一个）、主要人物、环境背景、情感目标、事件因果关系、技术路线、摄影方式与画幅；再写提示词。
- 模式：恋人视角、人间烟火、家庭温情、时代记忆、日常 Vlog、人物故事六选一；模式须写进方案，不堆叠多模式。
- 优先使用正向、自然、具体的导演语言。推荐生活纪实导演语言：`Natural, relaxed and emotionally believable performance, subtle organic facial expressions, expressive eyes, spontaneous micro-expressions, anatomically natural facial movement, authentic human presence, authentic everyday smartphone footage.`（手机随拍场景）或 `authentic everyday home video footage.`（家庭录像场景）。
- 肤质：所有人物统一默认 Clean Skin，皮肤描述使用用户定稿的 Clean Skin 句子；禁止主动推荐或自动切换 Natural Skin，除非用户明确要求。
- 仅保留与当前场景直接相关的限制词：时代场景加时代一致性限制（智能手机、现代汽车、共享单车、LED 屏、现代服装、现代建筑）；手部特写场景加手部结构限制（多指、穿模、粘连）；其余场景不堆叠全部模块规则。
- 年代影像：1990 年代家庭录像优先 4:3 及适度模拟录像质感——`subtle analog videotape noise, slightly softened detail and natural camcorder color response`；不是电影胶片效果，不得使用电影颗粒、划痕、暗角等胶片语言；不得默认所有怀旧场景都泛黄、划痕、胶片颗粒或低画质。
- 环境原声：生活纪实默认不添加背景音乐，用户明确要求除外；音频能力未经验证时必须说明，不得承诺一定生成。
- 质量验收：区分抽帧验收、连续动态验收和音频验收；动态与音频项目须标注待验收，交用户终验。

## 多段长片用语（V1.1-dev）

- 多段提示词中用“尽可能保持人物场景连贯”，不用“保证人物场景连贯”。不承诺跨段不换脸、不承诺场景不断裂。
