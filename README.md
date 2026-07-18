# 地点文旅 Grok Skill

一个面向 Grok / Grok Imagine 单图视频入口的家乡文旅短片生产 Skill。

输入地点后，它会研究当地地标、代表性特产、产地环境、劳动场景与山川全景，并将一条文旅宣传片拆成可逐张生成的镜头、独立转场和剪映交接表。

## 核心结构

```text
地标投掷
→ 巨型特产拆解
→ T1 特产纹理隧道
→ FPV 穿越产地
→ T2 叶片/水花擦镜
→ 劳动者展示丰收
→ T3 礼盒遮挡
→ 礼盒移开揭示家乡山川
```

默认输出 5 条主镜头与 3 条独立转场镜头，共 8 条单图视频素材，最终交给用户在剪映中添加 BGM、音效、字幕和卡点微调。

## 能做什么

- 联网核实地点、地标、特产、产地和真实包装
- 规划 8 张单图视频起始帧
- 为每张起始图生成独立图片提示词
- 为每条 Grok 视频生成单动作、单运镜提示词
- 设计 T1、T2、T3 三条可独立生成的转场
- 输出 15 秒静音剪映时间线和切点
- 支持完整 8 镜头模式与更省次数的 5 镜头经济接力模式
- 默认禁止字幕、网页水印、平台角标、二维码、额外 LOGO 和乱码

## 安装

克隆到 Codex / Agent 的全局 Skills 目录：

```bash
git clone https://github.com/xiaochen8360/hometown-tourism-grok-skill.git \
  ~/.agents/skills/hometown-tourism-grok
```

重新打开 Codex 任务后，即可通过 `$hometown-tourism-grok` 调用。

## 使用示例

```text
使用 $hometown-tourism-grok 为[地点]制作一套15秒家乡旅游片。
要求包含[家乡地标]、[代表性特产]、[产地环境]和[山川全景]；
每条视频只使用一张起始图，直接生成独立转场，最终由我在剪映配乐和微调。
```

也可以直接说：

```text
使用 地点文旅 Grok 做“[地点]”。
```

## 默认交付结构

```text
<地点>-hometown-tourism-grok/
├── research.md
├── platform-notes.md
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

## 平台边界

- 默认以用户当前 Grok 界面的实测能力为准。
- 用户没有明确要求 API 时，按“一张起始图生成一条视频”设计。
- 不依赖 Grok 生成可控 BGM；自动声音默认在剪映静音。
- xAI 产品入口、模型、时长、分辨率、声音与费用可能变化，使用 API 前应重新核对官方文档。
- Grok 官方平台水印不等同于画面内随机水印；平台水印及内容标识应遵守平台规则。

## 仓库范围

本仓库只包含可复用 Skill 框架，不包含具体地点项目、生成图片、视频、礼盒素材、API Key、账号配置或环境文件。
