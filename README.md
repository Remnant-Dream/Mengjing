# 梦景 · Mengjing

在 Windows 上做 Minecraft BBS 动画。可以自己操作，也可以让能访问本机的 AI 助手帮忙。

## V2 Beta 1　空白工作台 + 可选方块人

**[下载安装器](https://github.com/Remnant-Dream/Mengjing/releases/download/v2.0.0-beta.1/Mengjing-2.0.0-beta.1-win-x64.exe)**　·　**[下载方块人基础包](https://github.com/Remnant-Dream/Mengjing/releases/download/v2.0.0-beta.1/Mengjing-BlockActors-1.0.0.mjpack.zip)**　·　[手动教程](V2/README.md)　·　[发布页及校验值](https://github.com/Remnant-Dream/Mengjing/releases/tag/v2.0.0-beta.1)

第一次用，先打开安装器。看过下载来源后，点 **开始安装**，在终端按 **Y** 确认。打开工作台后，点 **导入整合包**，选择下载的方块人 ZIP，确认安装并 **启用资源**。在 **一键制作 → 选择流程** 中试一下 6 体模板。

想把这些操作交给 AI，复制下面这句话。

> 请按 https://github.com/Remnant-Dream/Mengjing/blob/v2.0.0-beta.1/V2/AGENT.md 安装梦景 V2 和方块人基础包，跑一次 6 体示例。需要下载依赖时让我自己确认，不开游戏，最后告诉我是否成功。

- **空白版**提供节点画布、实例管理、可迁移工程和 Agent 接入。可以先只装工作台，以后再加资源。
- **方块人基础包**带 6、11、12 体、二维皮肤、眼动和 11 个基础动作。[换皮和导出说明](V2/README.md)。
- **运行环境**为 Windows x64、Edge 和 .NET Framework 4.8。安装器约 1 MiB，首次从原站获取约 40 MiB 依赖，无需提前装 Python 或游戏。当前为未签名测试版，遇系统拦截请先核对来源。
- [给 Agent 的 V2 指南](V2/AGENT.md)　·　[V2 文件和依赖清单](V2/dependencies.json)　·　[试用说明](V2/NOTICE.md)

---

## V1　原版四秒试拍与教程

以下内容对应 [v0.1.0-preview.1](https://github.com/Remnant-Dream/Mengjing/releases/tag/v0.1.0-preview.1)。V1 和 V2 可以分别使用，安装目录和制作流程不同。

**把一句话变成能在 BBS 里继续修改的镜头。** 梦景是面向 Minecraft Java 版动画创作者的 Windows 桌面工具。你可以写下想拍的画面，跟 AI 敲定分镜，再用梦景把制作计划生成影片工程。

[查看 Windows 试用版、对应源码和无声演示](https://github.com/Remnant-Dream/Mengjing/releases/tag/v0.1.0-preview.1)　·　[跟着教程试拍四秒](QUICKSTART.md)　·　[反馈问题](https://github.com/Remnant-Dream/Mengjing/issues)

### 让自己的 Agent 帮你试拍

把下面这句话发给能下载文件、在本机执行命令的 Agent。只想离线试拍，删掉最后一句即可。

> 请按 https://github.com/Remnant-Dream/Mengjing/blob/main/AGENT_QUICKSTART.md 的 V1 指南安装梦景 V1。优先用我发的 Windows ZIP，没有就下载。跑通四秒试拍，导出并重新导入。再给独立的 Fabric 1.20.1 测试实例补齐必需模组，保留我原来的整合包和存档。

**[Agent 从这里开始](AGENT_QUICKSTART.md)**　·　[版本与依赖清单](dependencies.json)　·　[手动操作教程](QUICKSTART.md)

网络慢时，朋友可以把同一份 [Windows ZIP](https://github.com/Remnant-Dream/Mengjing/releases/download/v0.1.0-preview.1/Mengjing-0.1.0-preview.1-windows-x64.zip) 直接发给你。桌面试拍不需要装游戏。游戏内播放另需 Java 17、Minecraft Java 1.20.1、Fabric Loader、Fabric API 和 BBS FS。Agent 能执行到哪一步取决于本机工具、启动器和授权。

[![梦景无声介绍片封面。旅人在路灯下抬头，一架纸飞机划过夜空。](images/cover.jpg)](https://github.com/Remnant-Dream/Mengjing/releases/tag/v0.1.0-preview.1)

### 不接 AI，先拍一次

入夜，旅人在路灯下抬头。把纸飞机留在画面外，观众能从眼神看出他注意到了什么吗？

完整解压文件名以 `windows-x64.zip` 结尾的包，双击 **梦景.exe**。点 **看四秒试拍**，把开始抬头的时机从第 24 刻挪到第 32 刻。只差 0.4 秒，看看哪一次更像突然发现了什么。两个例子和基础制作工具已随包提供，不需要先安装 Skill、Python 或 Minecraft。

![工程试拍页。旅人抬头，时间线上列出视线、头部与肩膀的先后。](images/studio.png)

### 拍自己的镜头

| 想做的事 | 在梦景里怎么做 |
|---|---|
| 先拿到故事和分镜 | 写下想法，选择「先看文字方案」。预览任务单，打包后自行交给 AI。 |
| 已经知道要拍什么 | 选「只做可编辑工程」。对方可以交回符合格式的 `plan.json`，有工具执行环境时也能直接生成工程。 |
| 想保留角色的原脸 | 添加 64×64 宽臂 PNG，点「指定皮肤」。默认保留原图，需要眼动时先核对五格对照。 |
| 想使用自己的拍摄说明 | 在 Skill 库导入 Markdown、含 `SKILL.md` 的 ZIP 或兼容的说明库备份。选「用于本次」才会带入任务。 |
| 想在 BBS 里精修 | 在「工程试拍」打开制作计划，按需核对原任务，导出 ZIP。解压后先读「先读我.md」。 |

### 它能做到哪一步

- **桌面试用版**以 Windows 11 x64、Edge 为开发测试环境。制作计划支持 6、11、12 段方块人、原版方块布景、关键帧、手持物、工位和原生屏幕字幕。默认不加字幕。大型场地和长片请先分段。
- **本地文件**由你掌握。程序不登录 AI、不代发任务、不写入存档。导入的 Skill 只读取说明，不会安装脚本。分享前请核对任务中的原始文件和说明。
- **离线预览**用于看节奏和构图。自定义预览需要 OpenGL 3.3。目标环境为 Minecraft Java 1.20.1、BBS FS 2.7。实际材质、光照、遮挡和播放需要在游戏里确认。桌面版直接交付可编辑工程。
- **外部 AI**由你选择。任务包附输入格式和例子，不保证任意模型都能一次生成正确计划。遇到不支持的动作或道具，请先缩小到一个镜头试拍。

### 一起试镜

欢迎在 [Issues](https://github.com/Remnant-Dream/Mengjing/issues) 说说想拍的镜头、卡在哪一步，或附一份去掉个人素材的最小计划。请写清版本号、系统、操作步骤和报错，避免上传私人皮肤、账号或完整存档。

代码包对应这次桌面试用版的功能范围。许可说明和第三方组件清单见包内「第三方与素材说明.md」。梦景自有代码和素材尚未另行授予通用开源许可。

<details>
<summary>研发版本记录</summary>

项目使用 AI 辅助开发。维护者保留的研发快照 01 收录了部分设计文档、代码和测试记录。原始压缩包的 SHA-256 校验值供后续核对。

```text
b79909df0ee203febf80a61907071df989ff282efcfd24bd6afd0f18427f1b7b
```

</details>

梦景是独立的社区项目，与 Mojang、Microsoft 和 BBS 项目没有官方隶属关系。
