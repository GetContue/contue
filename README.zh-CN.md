# Contue

[English](README.md) · 简体中文

**让不同 Agent 追踪同一个事项：最新说明、逐点状态、变更记录。**

或许你经常在不同 Agent 之间切换沟通同一个话题，需要 Agent 总结当前话题，早已习惯了复制再粘贴，或是写成一篇 Markdown 文件带给下一个 Agent。

显然，这不是一个高效且直观的方式。现在可以使用 Contue 追踪同一个事项：每个事项有自己的编号（比如 Q12），装上插件后，Agent 会把相关的讨论自动评论到对应的事项下面。换下一个 Agent，报出编号就能接着做。

你也可以随时让 Agent 整合过往的讨论，形成新的事项说明，接手不用再翻旧内容；而在你有需要的时候，完整的历史信息又都翻得出来。

结果也不必混在一大段总结里。Agent 分条记在事项里，每条有自己的状态，由状态机管理：已执行、复验通过、发现问题、已修复。哪几条待处理，打开就能看到。

派给子 Agent 的任务，完成后同样写回事项，不再埋在对话里。改界面时，Agent 还能截下改前改后的图、框出问题和改动，放进事项对照验收。

当然，让 Agent 读写事项会多消耗一些 Tokens，Contue 也为此做了处理：

1. **按账本号返回差异：** 每个 Agent 有独立账本号，会话压缩前再读同一事项只返回变化部分，压缩后再给全量。
2. **整合过的内容不重复读：** 已写进事项说明的评论，接手时不再逐条重给。
3. **记录不用再写一遍：** 本机版在支持钩子的 Agent 上直接收下回答，无需额外调用工具。

Contue 支持本机 MCP 和云端 HTTP MCP。装 Mac 版即可本机使用，免费、无需注册，记录默认存在你的电脑上；云端 Agent、网页对话或没有 Mac 时，注册后连接云端即可。

支持 Claude Code、Codex、Cursor 等。下载：[getcontue.com/download](https://getcontue.com/download)（Mac 版需 Apple 芯片、macOS 15 以上） · [官网](https://getcontue.com/zh)

https://github.com/user-attachments/assets/35f9feea-59c5-4b12-be84-4d8adbdaf1e8

<img src="assets/shot-issue.png" alt="一个事项：事项说明、结果、时间线" width="900">

一个真实项目往往要经历多轮讨论、修改和检查，参与的也不止一个 Agent。常见的问题是：

- 同一件事分散在多个对话里，进度只能靠人记。
- 换一个 Agent，要重新复制上下文，或者先存进 Obsidian 再转过去。
- 过程缺少记录；即使记了也是大段文字，分不清哪些已完成、哪些验证过。
- Agent 报告完成，实际没有经过验证。
- 几周之后，当初为什么这样决定已经无从查起。

Contue 是面向 AI Agent 的事项追踪工具。一件事对应一个事项，Agent 在处理过程中记录决定、改动和验证结果；每次改动由谁、在何时完成都可追溯。长期积累下来，这些记录就是项目的记忆。

## 工作方式

Skill 规定 Agent 何时读取事项、如何记录。讨论内容由回答结束时触发的钩子写入时间线（云端接入或工具不支持该钩子时，改由 Agent 调用 MCP 工具写评论）；创建事项和记录结果通过 MCP 工具完成。

上手：连接 Agent 后，对它说「给这个问题开个事项」，照常讨论即可。之后在任意一个已连接的 Agent 里说「处理 Q12」。

## 完成与验证分开记录

在我们自己的项目里，经过复查的结果有 1640 条，**其中四分之一被打回过。**

<img src="assets/shot-history.png" alt="一条结果的经过：已执行、打回、修好、通过、又打回、修好、通过" width="900">

每条结果单独带状态：**✓** 已执行，待复查 · **✓✓** 复验通过 · **✕** 发现问题 · 已修复，待再次复查。

图中这一条通过了代码审查，在真机上测试仍然无效，随即被打回。

## 界面问题，截图验收

改界面时，Agent 自己截图，在图上框出问题并逐处写明；改完再截一张，框出改在哪里。两张放在事项的同一图号下，打开就能对照改前改后，快速验收。

<img src="assets/before-after-zh.png" alt="同一个事项上的改前和改后：左边是框出的问题，右边是改好的页面" width="900">

*Contue 设置窗口的一次改动。*

## 用笔记汇总一批事项

<img src="assets/shot-note.png" alt="发版清单笔记和它下面挂的事项" width="900">

笔记保存长期有效的内容，如目标、规范和清单。事项挂在笔记下，通过后自动打勾。我们发版前的体检，就是一篇笔记下的 31 个事项。

## 派出去的任务，结果可追溯

在任意一个 Agent 的对话里，让它启动另一个 Agent 处理某个事项。子 Agent 的汇报原本只返回当前对话，很快被后续内容淹没，或在上下文压缩时丢失。有了事项，它完成后还会把结果写上去：事项就是看板，每条结果都带状态、记录人和时间。下面是在一个对话里处理 30 个事项的情况：

<img src="assets/handoff-fan-zh.png" alt="一个对话分 4 批派出 30 个事项，每项由子 Agent 分别执行和复验，其中 12 项打回后通过" width="900">

也可以指定子 Agent 按某个 Skill 验收，结论逐条标注在结果上：通过，或打回并说明原因。

*启动子 Agent 需要本机已安装对应的命令行工具。*

## 长期价值

<img src="assets/long-term-v3-zh.jpg" alt="一个问题点亮十四个相关事项：一部分是搜到的，其余顺着提及找到" width="900">

做过的决定和失败的尝试都保留在事项中，构成 Agent 的 RAG（检索增强生成）知识库：先检索出与问题相关的事项，再沿记录回溯，还原前因后果。

上图是在我们自己的事项上做的一次搜索：**蓝色**为搜索结果；**铜色**不在前 15 条结果中，是沿提及关系找到的。

- **提及自动建立：** 写到另一个事项号，对方事项会增加一条带原文的反向记录。
- **按语义搜索（可选）：** 在本机计算（需安装 Ollama），过去的 Agent 会话也能搜到。
- **相关事项推送（可选）：** 发送消息时把相关事项提供给 Agent，支持 Claude Code、Codex、Antigravity、Z Code。

## 用 Contue 做 Contue

<img src="assets/shot-board.png" alt="Contue 项目自己的看板：全部 1192 个事项，按状态筛选" width="900">

从 2026 年 9 月到 12 月 10 日，Contue 项目本身记录了 1192 个事项。Claude Code、Codex、Cursor、Grok Build、Antigravity、OpenCode、Z Code 都参与过记录。

看其中三个（英文）：[截图验收](examples/settings-screenshot-check.md) · [打回后重做的修复](examples/resumable-upload.md) · [六周后又被翻出来的决定](examples/old-decision-comes-back.md)。

## 使用须知

- **Token：** Skill 会占用上下文，读取和记录事项也会消耗 token。
- **记录标记：** 回答末尾会附一小段标记，钩子据此写入时间线，无需额外的工具调用。格式有误时，下一轮会提示。

  ```
  〔recorded Q12〕
  〔user_opinion Q12〕
  Keep the typed input when submit fails.
  〔/user_opinion〕
  ```

## 安装

### Mac 版

[下载](https://getcontue.com/download)（Apple 芯片，macOS 15 以上），打开「设置 → 连接 Agent → 本机」。

### 云端

适用于云端 Agent、网页对话，以及未安装 Mac 版的设备。邮箱注册即可使用，附送 100 MB 空间。自动记录钩子随 Mac 版提供；云端接入时，评论和结果由 Agent 调用 MCP 工具写入。

**编码 Agent：安装插件**（连接和 Skill 一次装好）。

```
# Claude Code
/plugin marketplace add GetContue/contue
/plugin install contue-cloud@getcontue

# Codex
codex plugin marketplace add GetContue/contue
codex plugin add contue-cloud@getcontue
```

Cursor：把本仓库添加为插件源，再安装 `contue-cloud`。

**网页对话（ChatGPT、Gemini 等）或不支持插件的工具：单独连接 MCP。** 添加 `https://getcontue.com/mcp`，登录授权，再上传 [Skill](https://getcontue.com/skills/contue-cloud.zip)，Agent 才会主动记录。

插件和单独连接只需选一种。远程服务器、云端容器等无法打开浏览器登录的环境，可改用设备码或访问令牌；这类环境上传附件前，需把 `getcontue.com` 加入网络白名单。步骤见[文档](https://getcontue.com/zh/docs)。

## 数据、价格与开源

- 使用 Mac 版时，事项默认保存在本机；开启 Contue Cloud 并选择同步内容后才上传。
- 本机使用免费，无需账号。注册附送 100 MB 云空间；付费套餐仅空间大小不同，后续开放。
- iPhone 看板 App 已上架 App Store（中国区暂未上架）；网页版将根据实际需求开发。
- 本仓库包含插件（MIT 许可）：`plugins/contue-cloud/` 从这里安装；`plugins/contue/` 是本机插件，**随 Mac 版安装包提供，无需从这里安装。**
- Mac 端代码计划在后续完整开源。

[数据结构](docs/data-model.zh-CN.md) · [文档](https://getcontue.com/zh/docs) · [价格](https://getcontue.com/zh/pricing) · [隐私](https://getcontue.com/privacy) · [条款](https://getcontue.com/terms)

## 团队

Contue 由 Contue 团队开发，团队每天用它开发 Contue 本身。

联系方式：[support@getcontue.com](mailto:support@getcontue.com)
