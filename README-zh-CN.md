<div align="center">
    <img src="./media/logo_small.webp" alt="Spec Kit Logo"/>
    <h1>🌱 Spec Kit</h1>
    <h3><em>更快地构建高质量软件</em></h3>
</div>

<p align="center">
    <strong>一个开源工具包，让您专注于产品场景和可预测的结果，而不是从头开始编写每一行代码。</strong>
</p>

<p align="center">
    <a href="https://github.com/github/spec-kit/actions/workflows/release.yml"><img src="https://github.com/github/spec-kit/actions/workflows/release.yml/badge.svg" alt="Release"/></a>
    <a href="https://github.com/github/spec-kit/stargazers"><img src="https://img.shields.io/github/stars/github/spec-kit?style=social" alt="GitHub stars"/></a>
    <a href="https://github.com/github/spec-kit/blob/main/LICENSE"><img src="https://img.shields.io/github/license/github/spec-kit" alt="License"/></a>
    <a href="https://github.github.io/spec-kit/"><img src="https://img.shields.io/badge/docs-GitHub_Pages-blue" alt="Documentation"/></a>
</p>

---

## 📋 目录

- [🤔 什么是规格驱动开发？](#-什么是规格驱动开发)
- [⚡ 快速开始](#-快速开始)
- [📽️ 视频演示](#️-视频演示)
- [🤖 支持的 AI 助手](#-支持的-ai-助手)
- [🔧 Specify CLI 参考](#-specify-cli-参考)
- [📚 核心理念](#-核心理念)
- [🔧 前置要求](#-前置要求)
- [🔍 故障排除](#-故障排除)
- [💬 支持](#-支持)
- [📄 许可证](#-许可证)

## 🤔 什么是规格驱动开发？

规格驱动开发（Spec-Driven Development）**颠覆了传统软件开发模式**。几十年来，代码一直是王道——规格说明只是我们构建并在"真正的编码工作"开始后就丢弃的脚手架。规格驱动开发改变了这一点：**规格说明变得可执行**，直接生成可工作的实现，而不仅仅是指导实现。

## ⚡ 快速开始

### 1. 安装 Specify CLI

选择您喜欢的安装方式：

#### 方式 1：持久安装（推荐）

一次安装，到处使用：

```bash
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
```

然后直接使用该工具：

```bash
specify init <项目名称>
specify check
```

升级 specify 工具：

```bash
uv tool install specify-cli --force --from git+https://github.com/github/spec-kit.git
```

#### 方式 2：一次性使用

无需安装直接运行：

```bash
uvx --from git+https://github.com/github/spec-kit.git specify init <项目名称>
```

**持久安装的优势：**

- 工具保持安装状态并在 PATH 中可用
- 无需创建 shell 别名
- 使用 `uv tool list`、`uv tool upgrade`、`uv tool uninstall` 更好地管理工具
- 更简洁的 shell 配置

### 2. 建立项目原则

在项目目录中启动您的 AI 助手。`/speckit.*` 命令将在助手中可用。

使用 **`/speckit.constitution`** 命令创建项目的治理原则和开发指南，这将指导所有后续开发。

```bash
/speckit.constitution 创建专注于代码质量、测试标准、用户体验一致性和性能要求的原则
```

### 3. 创建规格说明

使用 **`/speckit.specify`** 命令描述您想要构建的内容。专注于**做什么**和**为什么**，而不是技术栈。

```bash
/speckit.specify 构建一个可以帮我将照片组织到不同相册中的应用。相册按日期分组，可以在主页面上通过拖放重新组织。相册永远不会嵌套在其他相册中。在每个相册内，照片以瓷砖式界面预览。
```

### 4. 创建技术实施计划

使用 **`/speckit.plan`** 命令提供您的技术栈和架构选择。

```bash
/speckit.plan 应用使用 Vite，库的数量最少。尽可能使用原生 HTML、CSS 和 JavaScript。图像不会上传到任何地方，元数据存储在本地 SQLite 数据库中。
```

### 5. 分解为任务

使用 **`/speckit.tasks`** 从实施计划创建可执行的任务列表。

```bash
/speckit.tasks
```

### 6. 执行实施

使用 **`/speckit.implement`** 执行所有任务并根据计划构建您的功能。

```bash
/speckit.implement
```

详细的分步说明，请参阅我们的[综合指南](./spec-driven.md)。

## 📽️ 视频演示

想看 Spec Kit 的实际应用？观看我们的[视频演示](https://www.youtube.com/watch?v=a9eR1xsfvHg&pp=0gcJCckJAYcqIYzv)！

[![Spec Kit 视频标题](/media/spec-kit-video-header.jpg)](https://www.youtube.com/watch?v=a9eR1xsfvHg&pp=0gcJCckJAYcqIYzv)

## 🤖 支持的 AI 助手

| 助手                                                     | 支持 | 说明                                             |
|-----------------------------------------------------------|---------|---------------------------------------------------|
| [Claude Code](https://www.anthropic.com/claude-code)      | ✅ |                                                   |
| [GitHub Copilot](https://code.visualstudio.com/)          | ✅ |                                                   |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | ✅ |                                                   |
| [Cursor](https://cursor.sh/)                              | ✅ |                                                   |
| [Qwen Code](https://github.com/QwenLM/qwen-code)          | ✅ |                                                   |
| [opencode](https://opencode.ai/)                          | ✅ |                                                   |
| [Windsurf](https://windsurf.com/)                         | ✅ |                                                   |
| [Kilo Code](https://github.com/Kilo-Org/kilocode)         | ✅ |                                                   |
| [Auggie CLI](https://docs.augmentcode.com/cli/overview)   | ✅ |                                                   |
| [CodeBuddy CLI](https://www.codebuddy.ai/cli)             | ✅ |                                                   |
| [Roo Code](https://roocode.com/)                          | ✅ |                                                   |
| [Codex CLI](https://github.com/openai/codex)              | ✅ |                                                   |
| [Amazon Q Developer CLI](https://aws.amazon.com/developer/learning/q-developer-cli/) | ⚠️ | Amazon Q Developer CLI [不支持](https://github.com/aws/amazon-q-developer-cli/issues/3064)斜杠命令的自定义参数。 |
| [Amp](https://ampcode.com/) | ✅ | |

## 🔧 Specify CLI 参考

`specify` 命令支持以下选项：

### 命令

| 命令     | 描述                                                    |
|-------------|----------------------------------------------------------------|
| `init`      | 从最新模板初始化新的 Specify 项目      |
| `check`     | 检查已安装的工具（`git`、`claude`、`gemini`、`code`/`code-insiders`、`cursor-agent`、`windsurf`、`qwen`、`opencode`、`codex`） |

### `specify init` 参数和选项

| 参数/选项        | 类型     | 描述                                                                  |
|------------------------|----------|------------------------------------------------------------------------------|
| `<project-name>`       | 参数 | 新项目目录的名称（如果使用 `--here` 则可选，或使用 `.` 表示当前目录） |
| `--ai`                 | 选项   | 要使用的 AI 助手：`claude`、`gemini`、`copilot`、`cursor-agent`、`qwen`、`opencode`、`codex`、`windsurf`、`kilocode`、`auggie`、`roo`、`codebuddy`、`amp` 或 `q` |
| `--script`             | 选项   | 要使用的脚本变体：`sh`（bash/zsh）或 `ps`（PowerShell）                 |
| `--ignore-agent-tools` | 标志     | 跳过 AI 代理工具（如 Claude Code）的检查                             |
| `--no-git`             | 标志     | 跳过 git 仓库初始化                                          |
| `--here`               | 标志     | 在当前目录初始化项目，而不是创建新目录   |
| `--force`              | 标志     | 在当前目录初始化时强制合并/覆盖（跳过确认） |
| `--skip-tls`           | 标志     | 跳过 SSL/TLS 验证（不推荐）                                 |
| `--debug`              | 标志     | 启用详细调试输出以进行故障排除                            |
| `--github-token`       | 选项   | 用于 API 请求的 GitHub 令牌（或设置 GH_TOKEN/GITHUB_TOKEN 环境变量）  |

### 示例

```bash
# 基本项目初始化
specify init my-project

# 使用特定 AI 助手初始化
specify init my-project --ai claude

# 使用 Cursor 支持初始化
specify init my-project --ai cursor-agent

# 使用 Windsurf 支持初始化
specify init my-project --ai windsurf

# 在当前目录初始化
specify init . --ai copilot
# 或使用 --here 标志
specify init --here --ai copilot

# 强制合并到当前（非空）目录而不确认
specify init . --force --ai copilot
# 或
specify init --here --force --ai copilot

# 跳过 git 初始化
specify init my-project --ai gemini --no-git

# 启用调试输出以进行故障排除
specify init my-project --ai claude --debug

# 使用 GitHub 令牌进行 API 请求（对企业环境有帮助）
specify init my-project --ai claude --github-token ghp_your_token_here

# 检查系统要求
specify check
```

### 可用的斜杠命令

运行 `specify init` 后，您的 AI 编码助手将可以访问这些用于结构化开发的斜杠命令：

#### 核心命令

规格驱动开发工作流的基本命令：

| 命令                  | 描述                                                           |
|--------------------------|-----------------------------------------------------------------------|
| `/speckit.constitution`  | 创建或更新项目治理原则和开发指南 |
| `/speckit.specify`       | 定义您想要构建的内容（需求和用户故事）        |
| `/speckit.plan`          | 使用您选择的技术栈创建技术实施计划     |
| `/speckit.tasks`         | 生成可执行的实施任务列表                     |
| `/speckit.implement`     | 执行所有任务以根据计划构建功能         |

#### 可选命令

用于增强质量和验证的附加命令：

| 命令              | 描述                                                           |
|----------------------|-----------------------------------------------------------------------|
| `/speckit.clarify`   | 澄清未充分指定的区域（建议在 `/speckit.plan` 之前使用；以前称为 `/quizme`） |
| `/speckit.analyze`   | 跨工件一致性和覆盖率分析（在 `/speckit.tasks` 之后、`/speckit.implement` 之前运行） |
| `/speckit.checklist` | 生成自定义质量检查清单，验证需求的完整性、清晰度和一致性（如"英语的单元测试"） |

## 📚 核心理念

规格驱动开发是一个结构化过程，强调：

- **意图驱动的开发**，规格说明在"如何做"之前定义"做什么"
- **丰富的规格创建**，使用护栏和组织原则
- **多步骤改进**，而不是从提示一次性生成代码
- **高度依赖**先进 AI 模型的规格解释能力

## 🔧 前置要求

- **Linux/macOS/Windows**
- [支持的](#-支持的-ai-助手) AI 编码助手
- [uv](https://docs.astral.sh/uv/) 用于包管理
- [Python 3.11+](https://www.python.org/downloads/)
- [Git](https://git-scm.com/downloads)

如果您在使用某个助手时遇到问题，请提交问题，以便我们改进集成。

## 🔍 故障排除

### Linux 上的 Git Credential Manager

如果您在 Linux 上遇到 Git 身份验证问题，可以安装 Git Credential Manager：

```bash
#!/usr/bin/env bash
set -e
echo "正在下载 Git Credential Manager v2.6.1..."
wget https://github.com/git-ecosystem/git-credential-manager/releases/download/v2.6.1/gcm-linux_amd64.2.6.1.deb
echo "正在安装 Git Credential Manager..."
sudo dpkg -i gcm-linux_amd64.2.6.1.deb
echo "正在配置 Git 使用 GCM..."
git config --global credential.helper manager
echo "正在清理..."
rm gcm-linux_amd64.2.6.1.deb
```

## 💬 支持

如需支持，请提交 [GitHub issue](https://github.com/github/spec-kit/issues/new)。我们欢迎错误报告、功能请求和关于使用规格驱动开发的问题。

## 📄 许可证

本项目根据 MIT 开源许可证的条款获得许可。有关完整条款，请参阅 [LICENSE](./LICENSE) 文件。

---

## 📖 详细的六步工作流程

### 步骤 1：建立项目原则

在项目文件夹中运行您的 AI 助手（例如 `claude`）。

第一步应该是使用 `/speckit.constitution` 命令建立项目的治理原则。这有助于确保所有后续开发阶段的决策一致性：

```text
/speckit.constitution 创建专注于代码质量、测试标准、用户体验一致性和性能要求的原则。包括关于这些原则应如何指导技术决策和实施选择的治理。
```

此步骤创建或更新 `.specify/memory/constitution.md` 文件，其中包含 AI 助手在规格说明、计划和实施阶段将参考的项目基础指南。

### 步骤 2：创建项目规格说明

建立项目原则后，您现在可以创建功能规格说明。使用 `/speckit.specify` 命令，然后提供您想要开发的项目的具体要求。

> **重要提示**
> 尽可能明确地说明您想要**构建什么**以及**为什么**。**此时不要关注技术栈**。

示例提示：

```text
开发 Taskify，一个团队生产力平台。它应该允许用户创建项目、添加团队成员、
分配任务、评论并以看板风格在看板之间移动任务。在此初始阶段的此功能中，
我们称之为"创建 Taskify"，让我们有多个用户，但用户将提前声明、预定义。
我想要五个用户分为两个不同的类别，一个产品经理和四个工程师。让我们创建三个
不同的示例项目。让我们为每个任务的状态设置标准的看板列，例如"待办"、
"进行中"、"审查中"和"完成"。此应用不会有登录功能，因为这只是
最初的测试，以确保我们的基本功能设置正确。
```

### 步骤 3：功能规格说明澄清

创建基线规格说明后，您应该在创建技术计划**之前**运行结构化澄清工作流程，以减少下游返工。

首选顺序：

1. 使用 `/speckit.clarify`（结构化）- 基于覆盖率的顺序提问，将答案记录在澄清部分。
2. 如果某些内容仍感觉模糊，可选择跟进自由形式的改进。

### 步骤 4：生成计划

您现在可以具体说明技术栈和其他技术要求。您可以使用项目模板中内置的 `/speckit.plan` 命令，并使用如下提示：

```text
我们将使用 .NET Aspire 生成此项目，使用 Postgres 作为数据库。前端应使用
Blazor server，具有拖放任务板和实时更新。应创建一个 REST API，包括项目 API、
任务 API 和通知 API。
```

### 步骤 5：使用 /speckit.tasks 生成任务分解

验证实施计划后，您现在可以将计划分解为可以按正确顺序执行的具体可操作任务。使用 `/speckit.tasks` 命令从实施计划自动生成详细的任务分解：

```text
/speckit.tasks
```

此步骤在您的功能规格目录中创建一个 `tasks.md` 文件，其中包含：

- **按用户故事组织的任务分解** - 每个用户故事成为一个单独的实施阶段，有自己的任务集
- **依赖关系管理** - 任务按顺序排列，以尊重组件之间的依赖关系（例如，模型在服务之前，服务在端点之前）
- **并行执行标记** - 可以并行运行的任务标记为 `[P]` 以优化开发工作流程
- **文件路径规范** - 每个任务包括应进行实施的确切文件路径
- **测试驱动开发结构** - 如果请求测试，则包括测试任务并按顺序在实施之前编写

### 步骤 6：实施

准备好后，使用 `/speckit.implement` 命令执行实施计划：

```text
/speckit.implement
```

`/speckit.implement` 命令将：

- 验证所有先决条件是否就绪（宪法、规格、计划和任务）
- 从 `tasks.md` 解析任务分解
- 按正确顺序执行任务，尊重依赖关系和并行执行标记
- 遵循任务计划中定义的 TDD 方法
- 提供进度更新并适当处理错误

> **重要提示**
> AI 助手将执行本地 CLI 命令（例如 `dotnet`、`npm` 等）- 确保您的计算机上安装了所需的工具。

实施完成后，测试应用并解决 CLI 日志中可能不可见的任何运行时错误（例如浏览器控制台错误）。您可以将这些错误复制粘贴回 AI 助手以解决。

---

## 🚀 开始使用的快速提示

1. **从小处开始**：先尝试一个简单的功能来熟悉工作流程
2. **详细的规格说明**：在规格阶段越详细，最终结果就越好
3. **使用澄清**：不要跳过 `/speckit.clarify` 步骤 - 它可以节省大量返工时间
4. **迭代改进**：您可以随时返回并改进规格说明、计划或任务
5. **遵循顺序**：按顺序遵循六个步骤以获得最佳结果

现在您已准备好开始使用 Spec Kit 构建高质量软件！🎉
