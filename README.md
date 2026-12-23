# 3d-builder

把一句想法、一张图或一段参考视频交给 Codex，和它一起做 3D 模型、场景或动画。你决定画面该是什么感觉，Codex 负责查找现成资源、选择工具、试做和检查结果。

**7 个技能，记住一个入口就够了。** 安装后，在 Codex 里试试这句话。

> $using-3d-studio 我想做一座在云里航行的图书馆。观众刚开始以为它在地面上，最后才发现整座楼在飞。先帮我想清楚这个瞬间，暂时别建模。

它可能先问你「观众最先看到什么，才会意识到图书馆离开了地面？」你可以回答「窗外的山顶慢慢沉下去，桌上的水却纹丝不动」。这两个细节就能决定下一步该画哪张分镜、镜头要不要动。

## 安装到 Codex

### 方法一 · 让 Codex 安装

复制下面整段发给 Codex。需要能访问 GitHub，并允许 Codex 写入个人技能目录。

```text
请用 $skill-installer 从 GitHub 仓库 alexkwok213/3d-builder 的 main 分支安装 skills/ 下的全部 7 个技能。
将它们分别安装到个人技能目录，保留各自的 agents/openai.yaml。
如果有同名技能，先比较内容，跳过相同版本，遇到本地改动先问我。
安装后列出实际安装的技能，并确认 using-3d-studio 能找到另外 6 个技能。
```

### 方法二 · 下载 ZIP 手动安装

1. [下载 7 个技能的合并包](https://github.com/alexkwok213/3d-builder/raw/refs/heads/main/packages/3d-builder.zip)，解压后找到 7 个技能文件夹。
2. 把这 7 个文件夹直接放到下表对应的目录。目录不存在时先创建。如果设置了 `CODEX_HOME`，使用该目录下的 `skills`。更新前先备份自己改过的同名技能。

| 系统 | 默认个人技能目录 | 怎么打开 |
| --- | --- | --- |
| macOS | `~/.codex/skills/` | Finder 按 ⌘⇧G，粘贴路径 |
| Windows | `%USERPROFILE%\.codex\skills\` | 粘贴到文件资源管理器地址栏 |
| Linux | `~/.codex/skills/` | 在文件管理器地址栏输入路径 |

3. 检查入口文件的位置。以 macOS 为例，应当是 `~/.codex/skills/using-3d-studio/SKILL.md`。如果下载的是 GitHub 的整个源码包，请打开其中的 `skills/`，只复制里面的 7 个文件夹。

**验证安装**　重启 Codex，开一个新对话，输入 `$using-3d-studio` 并选择「3D 创作入口」。试试上面的图书馆例子。找不到时，先检查目录是否多套了一层 `3d-builder`，再确认每个文件夹都有 `SKILL.md`。

## 怎么用

在作品的项目目录里打开 Codex。有参考素材就附上文件，或给出 Codex 能读取的路径。说清楚**想看到的东西**和**这次做到哪一步**，其余技术选择可以交给它。

### 想做一个模型

> $using-3d-studio 我想做一台旧潜水艇里的黄铜收音机，旋钮上的字被人摸掉了一半。先给我看同一台机器的正面、背面和侧面，等我选定材质再开工。

### 有一段参考视频

> $reading-3d-references 看我上传的视频，只分析 00:08 到 00:14。按顺序讲清楚谁先出手、对方怎么躲、镜头在哪里切。标出帧号，把看不清的地方单独列出来，先别制作。

### 想在 UE5 里自由漫游

> $using-3d-studio 我想在一座废弃的水下车站里走动，能凑近看售票机，也能飞到穹顶。先找可复用的模型和水下光照方案，再选一小段路线试做。给我看近景、远景和实测帧率。

### 接着做，或只查进度

> $delivering-3d-projects 检查这个项目已经渲染的帧，分别列出可用、缺失、损坏和旧版本。只汇报，别启动渲染，也别删文件。

## 什么时候用哪个技能

任务明确时可以直接点名。点击技能名就能读到完整提示词。

| 技能 | 适合的时机 | 你能据此判断什么 |
| --- | --- | --- |
| [using-3d-studio](skills/using-3d-studio/SKILL.md) | 新创意或接手旧工程 | 从哪里开始，哪些决定已经确认 |
| [brainstorming-3d](skills/brainstorming-3d/SKILL.md) | 还说不清想要的感觉 | 看概念图、分镜或多角度设计，选出方向 |
| [reading-3d-references](skills/reading-3d-references/SKILL.md) | 有照片、图纸或视频 | 哪些细节有依据，哪些动作需要再核实 |
| [sourcing-3d-resources](skills/sourcing-3d-resources/SKILL.md) | 准备做模型、材质或特效 | 哪些插件和资产值得复用，许可和适配成本如何 |
| [preparing-3d-projects](skills/preparing-3d-projects/SKILL.md) | 换设备、搭工程或准备批量渲染 | 试渲能否跑通，内存、磁盘和时间是否够用 |
| [iterating-3d-scenes](skills/iterating-3d-scenes/SKILL.md) | 样片像玩具、动作不连贯 | 用前后画面对比定位和验证问题 |
| [delivering-3d-projects](skills/delivering-3d-projects/SKILL.md) | 查进度、续渲、交付或清理 | 哪些帧能用，换台机器还缺什么 |

## 需要准备什么

- **讨论创意**可以从文字开始。找参考、生成概念图和分析视频，分别需要当前会话有对应的联网、图像或视频能力。
- **实际制作**需要目标机器能运行所选工具，例如 Blender 或 Unreal Engine 5，并允许 Codex 访问工程、调用软件。下载包只包含技能说明和界面配置，软件、模型、插件和渲染服务需要另外准备。
- **扩大制作前**先看有代表性的样品。概念图用来选方向，实际工程试渲用来验收画质。长时间全片渲染、付费和对外上传需要单独授权。
