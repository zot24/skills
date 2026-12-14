> Source: https://hermes-agent.nousresearch.com/docs/zh-Hans/



复制 Markdown

在 AI 中打开


# <a href="#hermes-agent" data-card="">Hermes Agent</a><span class="sr-only">复制锚点链接</span>

由 <a href="https://nousresearch.com" target="_blank" rel="noreferrer noopener">Nous Research</a> 构建的自我改进 AI 智能体。唯一内置学习循环的智能体——它从经验中创建技能，在使用过程中持续改进，主动提示自身持久化知识，并在会话间不断深化对你的建模。


<a href="/docs/zh-Hans/getting-started/installation" style="display:inline-block;padding:0.6rem 1.2rem;background-color:#FFD700;color:#07070d;border-radius:8px;font-weight:600;text-decoration:none"></a>

快速开始 →

<a href="https://github.com/NousResearch/hermes-agent" style="display:inline-block;padding:0.6rem 1.2rem;border:1px solid rgba(255,215,0,0.2);border-radius:8px;text-decoration:none"></a>

在 GitHub 上查看


## <a href="#安装" data-card="">安装</a><span class="sr-only">复制锚点链接</span>

**Linux / macOS / WSL2**

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>curl -fsSL https://hermesagent.com/install.sh | bash</code></pre>
</figure>

**Windows（原生，PowerShell）** — *早期测试版，[详情 →](/docs/zh-Hans/user-guide/windows-native)*

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>iex (irm https://hermesagent.com/install.ps1)</code></pre>
</figure>

请参阅完整的 **[安装指南](/docs/zh-Hans/getting-started/installation)**，了解安装程序的具体操作、按用户与 root 的目录布局以及 Windows 相关说明。

## <a href="#hermes-agent-是什么" data-card="">Hermes Agent 是什么？</a><span class="sr-only">复制锚点链接</span>

它不是绑定在 IDE 上的编程副驾驶，也不是对单一 API 的聊天机器人封装。它是一个**自主智能体**，运行时间越长，能力越强。它可以部署在任何地方——5 美元的 VPS、GPU 集群，或者闲置时几乎零成本的 serverless 基础设施（Daytona、Modal）。在 Telegram 上与它对话，同时让它在你从未亲自 SSH 登录的云端虚拟机上工作。它不依赖你的本地电脑。

## <a href="#快速链接" data-card="">快速链接</a><span class="sr-only">复制锚点链接</span>


|  |  |
|----|----|
| 🚀 **[安装](/docs/zh-Hans/getting-started/installation)** | 在 Linux、macOS、WSL2 或原生 Windows（早期测试版）上 60 秒完成安装 |
| 📖 **[快速入门教程](/docs/zh-Hans/getting-started/quickstart)** | 第一次对话及值得尝试的核心功能 |
| 🗺️ **[学习路径](/docs/zh-Hans/getting-started/learning-path)** | 根据你的经验水平找到合适的文档 |
| ⚙️ **[配置](/docs/zh-Hans/user-guide/configuration)** | 配置文件、提供商、模型及选项 |
| 💬 **[消息网关](/docs/zh-Hans/user-guide/messaging)** | 配置 Telegram、Discord、Slack、WhatsApp、Teams 等平台 |
| 🔧 **[工具与工具集](/docs/zh-Hans/user-guide/features/tools)** | 70+ 内置工具及其配置方式 |
| 🧠 **[记忆系统](/docs/zh-Hans/user-guide/features/memory)** | 跨会话持续增长的持久记忆 |
| 📚 **[技能系统](/docs/zh-Hans/user-guide/features/skills)** | 智能体创建并复用的程序性记忆 |
| 🔌 **[MCP 集成](/docs/zh-Hans/user-guide/features/mcp)** | 连接 MCP 服务器、过滤其工具，并安全扩展 Hermes |
| 🧭 **[在 Hermes 中使用 MCP](/docs/zh-Hans/guides/use-mcp-with-hermes)** | 实用的 MCP 配置模式、示例与教程 |
| 🎙️ **[语音模式](/docs/zh-Hans/user-guide/features/voice-mode)** | 在 CLI、Telegram、Discord 及 Discord 语音频道中进行实时语音交互 |
| 🗣️ **[在 Hermes 中使用语音模式](/docs/zh-Hans/guides/use-voice-mode-with-hermes)** | Hermes 语音工作流的实操配置与使用模式 |
| 🎭 **[个性与 SOUL.md](/docs/zh-Hans/user-guide/features/personality)** | 通过全局 SOUL.md 定义 Hermes 的默认风格 |
| 📄 **[上下文文件](/docs/zh-Hans/user-guide/features/context-files)** | 影响每次对话的项目上下文文件 |
| 🔒 **[安全](/docs/zh-Hans/user-guide/security)** | 命令审批、授权与容器隔离 |
| 💡 **[技巧与最佳实践](/docs/zh-Hans/guides/tips)** | 快速上手，充分发挥 Hermes 的潜力 |
| 🏗️ **[架构](/docs/zh-Hans/developer-guide/architecture)** | 底层工作原理 |
| ❓ **[常见问题与故障排查](/docs/zh-Hans/reference/faq)** | 常见问题及解决方案 |


## <a href="#核心功能" data-card="">核心功能</a><span class="sr-only">复制锚点链接</span>

- **闭环学习循环** — 智能体管理的记忆，配合定期提示、自主技能创建、使用中的技能自我改进、基于 FTS5 的跨会话召回与 LLM 摘要，以及 <a href="https://github.com/plastic-labs/honcho" target="_blank" rel="noreferrer noopener">Honcho</a> 辩证式用户建模
- **随处运行，不限于本地** — 6 种终端后端：本地、Docker、SSH、Daytona、Singularity、Modal。Daytona 和 Modal 提供 serverless 持久化——环境闲置时休眠，几乎零成本
- **在你所在的地方** — CLI、Telegram、Discord、Slack、WhatsApp、Signal、Matrix、Mattermost、Email、SMS、DingTalk、Feishu、WeCom、Weixin、QQ Bot、Yuanbao、BlueBubbles、Home Assistant、Microsoft Teams、Google Chat 等——通过一个网关支持 20+ 平台
- **由模型训练者构建** — 由 <a href="https://nousresearch.com" target="_blank" rel="noreferrer noopener">Nous Research</a> 创建，该实验室是 Hermes、Nomos 和 Psyche 背后的团队。支持 <a href="https://portal.nousresearch.com" target="_blank" rel="noreferrer noopener">Nous Portal</a>、<a href="https://openrouter.ai" target="_blank" rel="noreferrer noopener">OpenRouter</a>、OpenAI 或任意端点
- **定时自动化** — 内置 cron，可向任意平台投递
- **委托与并行** — 派生隔离的子智能体以并行处理多个工作流。通过 `execute_code` 实现程序化工具调用，将多步骤流水线压缩为单次推理调用
- **开放标准技能** — 兼容 <a href="https://agentskills.io" target="_blank" rel="noreferrer noopener">agentskills.io</a>。技能可移植、可共享，并通过 Skills Hub 接受社区贡献
- **完整的 Web 控制** — 搜索、提取、浏览、视觉、图像生成、TTS
- **MCP 支持** — 连接任意 MCP 服务器以扩展工具能力
- **研究就绪** — 批处理、轨迹导出、基于 Atropos 的 RL 训练。由 <a href="https://nousresearch.com" target="_blank" rel="noreferrer noopener">Nous Research</a> 构建——该实验室是 Hermes、Nomos 和 Psyche 模型背后的团队

## <a href="#面向-llm-和编程智能体" data-card="">面向 LLM 和编程智能体</a><span class="sr-only">复制锚点链接</span>

- <a href="https://hermesagent.com/docs/llms.txt" target="_blank" rel="noreferrer noopener">文档索引</a>列出各页面及其简短说明。
- <a href="https://hermesagent.com/docs/llms-full.txt" target="_blank" rel="noreferrer noopener">完整文档</a>将各页面合并为一个 Markdown 文件。


<a href="https://github.com/NousResearch/hermes-agent/edit/main/apps/docs/content/zh-Hans/index.mdx" class="inline-flex items-center justify-center rounded-md p-2 font-medium transition-colors duration-100 disabled:pointer-events-none disabled:opacity-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-fd-ring border bg-fd-secondary text-fd-secondary-foreground hover:bg-fd-accent hover:text-fd-accent-foreground px-2 py-1.5 text-xs gap-1.5 not-prose" target="_blank" rel="noreferrer noopener">在 GitHub 上编辑</a>

最后更新于


