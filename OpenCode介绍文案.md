# OpenCode：开源 AI 编程工具的新选择

AI 编程工具这两年卷疯了。Cursor、Copilot、Claude Code、Gemini CLI，一个比一个猛。但今天我要聊的这款，有点不一样。

它叫 OpenCode，完全开源，安装方式多到离谱。

## 安装：一行命令搞定，全平台通吃

很多 AI 编程工具只在 macOS 上跑得顺，Windows 用户二等公民。OpenCode 不搞这套。

最快的方式，一行命令：

```bash
curl -fsSL https://opencode.ai/install | bash
```

就这么简单。不管你用 macOS、Linux 还是 Windows，通吃。

如果你习惯用包管理器，OpenCode 几乎覆盖了所有主流方案：npm、Homebrew、Scoop、Chocolatey、Pacman、Nix，甚至可以用 mise。Windows 用户终于不用再被区别对待了。

还有一个安装细节我特别喜欢：安装目录完全可控。通过 `OPENCODE_INSTALL_DIR` 或 `XDG_BIN_DIR` 这些环境变量，你可以把 OpenCode 装到任何你想放的位置。这种尊重用户选择权的设计，很难得。

桌面版也在路上了。目前是 Beta 阶段，macOS、Windows、Linux 全平台覆盖，brew cask 和 scoop 都能一键安装。

## Agent 双模式：干活和探索，分得清清楚楚

OpenCode 内置了两个 Agent，按 Tab 键随时切换。

第一个是 **build**，默认 Agent，全权限。写代码、改文件、跑命令，无所顾忌。这就是你日常开发的主力。

第二个是 **plan**，只读 Agent。它默认禁止编辑文件，跑 bash 命令之前还会问你一声。这个设计太妙了。

你想探索一个陌生代码库，想梳理项目结构，或者想先搞清楚再动手改——切到 plan 模式，放心大胆地让它分析，不用担心它乱改你的代码。这就像请了一个顾问先帮你摸清情况，而不是一上来就动手拆墙。

还有一个 **general** 子代理，专门处理复杂搜索和多步骤任务。在消息里敲 `@general` 就能调用。你不需要操心它怎么工作，它自己会分析、搜索、汇总，最后给你结果。

## 总结

OpenCode 的野心很明显：做一个真正跨平台、开源、对用户友好的 AI 编程工具。

它不要求你绑定某个生态，不限制你的操作系统，不替你做安装路径的选择。build 和 plan 的双 Agent 设计，也体现出对开发者工作流有深入思考——写代码需要果断，探索代码需要谨慎，两种诉求它都照顾到了。

开源的好处不用多说：代码透明，社区驱动，不会被一家公司绑架。如果你正在找一个新的 AI 编程搭档，OpenCode 值得一试。
