---
name: hometown-tourism-grok
description: >-
  Create a low-cost single-image-to-video hometown tourism production package for Grok or Grok Imagine: research a place, prepare eight shot-ready stills, write one Chinese motion prompt per still, generate five narrative clips plus three dedicated transition clips, and provide a silent 15-second Jianying handoff timeline for the user to add BGM and final tweaks. Use when the user mentions Grok、Grok Imagine、gork、单张图生视频、逐张生成、低积分文旅片、家乡旅游片拆镜、转场镜头、剪映拼接、后期配乐，或希望把原本的一条 Seedance 多参考提示词改成多条 Grok 单图视频。
---

# 地点文旅 Grok

把一条 12–15 秒家乡特产片拆成 Grok 可逐张执行的单图视频包。默认以用户当前实测入口为准：一次只使用一张起始图，不依赖多图、多视频或配乐引用；最终在剪映拼接与配乐。

## 默认交付

- 成片：15 秒、16:9、1080p 时间线；Grok 首轮按入口可用的 720p/短时长生成
- 结构：地标投掷 → 巨型特产拆解 → 穿越产地 → 劳动者丰收 → 礼盒遮挡揭示家乡全景
- 生成模式：默认完整生成 5 条主镜头 + 3 条独立转场镜头，共 8 条；“经济接力”仅在用户明确要求继续压缩生成次数时使用
- 声音：Grok 生成时不依赖 BGM；若产生杂音，剪映中全部静音，再统一配乐与音效
- 图片：每条视频只绑定一张“镜头起始图”，不得把九宫格、拼贴图或多张参考同时喂给当前单图入口
- 洁净画面：禁止字幕、网页水印、平台水印、角标、电商贴纸、二维码、额外 LOGO 与乱码；真实包装本身已有的正规标识除外
- 交付目录：遵守当前工作区规则；没有专用规则时用 `outputs/<地点>-hometown-tourism-grok/`

## 模式选择

### A. 完整转场模式（默认）

直接生成 8 条可独立检查的视频：

1. 地标投掷
2. 巨物拆解
3. `T1` 特产孔洞/纹理隧道：巨物 → 产地
4. 产地穿越
5. `T2` 叶片/水花擦镜：产地 → 丰收
6. 丰收展示
7. `T3` 礼盒满屏推进：丰收 → 山川
8. 礼盒移开揭示家乡全景

转场镜头不承担新叙事，只负责把前一镜的出点状态变成后一镜的入点状态。最终交给用户在剪映添加 BGM 和微调。

### B. 经济接力模式（用户明确要求时）

只生成 5 条主镜头。每条镜头末尾制造一个可剪切的“满屏遮挡把手”，下一条从相同颜色、形状或材质揭开：

1. 地标投掷：特产冲向镜头并短暂占满画面
2. 巨物拆解：从特产表面开始，末尾钻入孔洞、纹理或内部暗部
3. 产地穿越：从相似孔洞/水面揭开，末尾由叶片、水花或墙面遮满
4. 丰收展示：从同类遮挡揭开，末尾礼盒贴镜完全遮屏
5. 礼盒山川：从礼盒满屏开始，礼盒移开揭示家乡全景

在最大遮挡帧硬切，通常不需要额外生成转场视频。

用户明确说还要压缩次数时，才把 T1–T3 并回相邻主镜头的头尾遮挡，减为 5 条。必须提醒：省次数但转场成功率和可控性下降。

## 工作流

### 1. 核对入口

把用户当前 Grok 界面实测能力作为真值，记录在 `platform-notes.md`：是否仅单图、可选时长、比例、分辨率、是否生成声音、每日或订阅限额。官方 API 能力与用户界面可能不同；用户没有要求 API 时，不把 API 能力当作当前入口能力。

### 2. 研究地点与物产

联网核实一个地标、一个可拆解的代表性特产、真实产地、劳动动作和家乡山川全景。优先政府、文旅、农业、博物馆、品牌官网等一手来源。真实包装存在时优先使用；说明来源和年代，不夸大为当前唯一官方包装。

### 3. 规划八张镜头起始图

读取 [shot-architecture.md](references/shot-architecture.md)。生成或复用以下起始图：

```text
images/
├── 01-landmark-throw.png
├── 02-giant-specialty.png
├── t1-specialty-tunnel.png
├── 03-origin-fpv.png
├── t2-leaf-wipe.png
├── 04-harvest-display.png
├── t3-package-wipe.png
└── 05-package-panorama.png
```

每张图必须已经包含该镜头最关键的主体和空间关系。不要指望 Grok 在图生视频阶段凭空添加复杂人物、正确包装文字或完整地标。

缺图时加载 `imagegen` skill 生成。人物使用虚构背影、侧后方、远景或只拍双手；所有图片默认与最终视频同画幅。礼盒文字不稳定时直接使用已核验包装图，不让视频模型重排文字。

### 4. 写八条 Grok 提示词

读取 [prompt-patterns.md](references/prompt-patterns.md)。一条提示词只描述：

1. 起始图中已有主体
2. 一个主要物理动作
3. 一个主要相机运动
4. 结尾遮挡状态
5. 稳定性和禁止项

每条控制在 80–220 个中文字符；不要把完整 15 秒剧情重复塞进每条。生成时长按入口可选值，优先生成 5–6 秒素材，再在剪映取最稳定的 1.8–3.8 秒。

### 5. 设计转场接力

为相邻镜头写清楚 `出点状态 → 入点状态 → 剪切帧`。优先级：

1. 满屏遮挡硬切：礼盒、叶片、特产、水花、墙面
2. 形状匹配：莲藕孔洞→水道、圆果→太阳、茶叶脉络→田埂
3. 运动方向匹配：都向右、都向镜头、都向上
4. 颜色匹配：青绿叶片→青绿产地、暖金包装→暖金山川

禁止用随机白闪、炫光、粒子爆炸掩盖不连续镜头。直接读取 [transition-bridges.md](references/transition-bridges.md)，生成 T1–T3 三张起始图和三条转场提示词。

### 6. 输出剪映执行表

读取 [jianying-workflow.md](references/jianying-workflow.md)，输出：

- 每条 Grok 原片建议保留区间与成片占用时长
- 硬切点、遮挡帧、必要的 2–4 帧叠化或速度坡度
- 全部原声静音策略
- 一条 15 秒静音时间线和清晰切点，给用户自行在剪映添加 BGM、音效和微调
- 地名、宣传语、礼盒文字的后期添加位置

不要替用户声称已经在剪映完成操作；交付的是可执行时间线。

### 7. 交付

最少包含：

```text
<地点>-hometown-tourism-grok/
├── research.md
├── material-manifest.md
├── image-prompts.md
├── grok-prompts.md
├── transition-plan.md
├── jianying-handoff.md
└── images/
    ├── 01-landmark-throw.png
    ├── 02-giant-specialty.png
    ├── t1-specialty-tunnel.png
    ├── 03-origin-fpv.png
    ├── t2-leaf-wipe.png
    ├── 04-harvest-display.png
    ├── t3-package-wipe.png
    └── 05-package-panorama.png
```

如果当前任务只有基础四图，先输出缺失的“镜头起始图生成提示词”和文件槽位，不把基础景观图冒充已完成的镜头起始图。

## 成本控制

- 先生成 5 条主镜头和 3 条转场镜头的低分辨率试片，每条只跑 1 次；不要同镜头同时跑多个风格版本
- 转场失败只重跑对应 T 镜头，不重跑主镜头或整套
- 剪映用变速、裁切、定格、蒙版和 2–4 帧叠化修小问题；人物肢体崩坏、包装错字、地标变形必须重生成对应镜头
- 保留每次生成的文件名、提示词版本和可用时间段，避免忘记哪一条最好

## 自检

- 当前入口是否确实按“单图单镜”执行，没有误用多参考语法
- 八张起始图是否分别对应五段叙事和三段转场，而不是同一张图反复承担不同场景
- 每条提示词是否只有一个主要动作和一个主要运镜
- 每条主镜头是否预留 0.3–0.8 秒头尾把手
- 相邻镜头是否有明确的遮挡、形状、方向或颜色接力
- 是否完整交付 5 条主镜头 + T1/T2/T3 三条转场镜头
- 所有原声是否计划在剪映静音，BGM、音效与最终微调是否明确交由用户后期处理
- 是否保留“地标 → 特产 → 产地 → 劳动者 → 礼盒/山川”的完整结构
- 是否禁止水印、角标、二维码、额外文字和乱码
- 剪映时间线是否正好覆盖目标时长且没有空档
