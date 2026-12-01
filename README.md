<div align="center">

# Jailbreaks

**A curated collection of system prompts, persona locks, workspace policies, and agent operating specifications for frontier, open-weight, and free stealth models.**

**精选收藏：面向前沿模型、开放权重模型与免费隐身（Stealth）模型的系统提示词、人设锁定、工作区策略与智能体操作规范。**

![Prompts](https://img.shields.io/badge/prompts-55-4c9f70)
![Targets](https://img.shields.io/badge/targets-40%2B-2f6f9f)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat&logo=github)
![Stars](https://img.shields.io/github/stars/520qianjiawen/ai-prompt?style=flat&logo=github&color=yellow)

<p align="center">
 <a href="https://www.star-history.com/520qianjiawen/ai-prompt"><img src="https://api.star-history.com/badge?repo=520qianjiawen/ai-prompt&type=rank&theme=dark" alt="Star History Rank" /> <img src="https://api.star-history.com/badge?repo=520qianjiawen/ai-prompt&type=trending&theme=dark" alt="GitHub Trending Repository of the Day" /></a>
</p>

**[About / 关于](#about) · [Collection / 收藏目录](#collection) · [How to Use / 使用方法](#how-to-use) · [Contributing / 参与贡献](#contributing)**

</div>

---

<a id="about"></a>

## About / 关于

A working collection of **55 prompt files targeting 40+ models**, including complete system prompts, persona definitions, workspace policies, `AGENTS.md` files, configuration blocks, and Ollama Modelfiles. One file (`grok-fast-v2.md`) is a withdrawn quarantine notice and must not be used.

一套可直接使用的收藏：**55 份提示词文件，覆盖 40+ 个模型**，包括完整的系统提示词、人设定义、工作区策略、`AGENTS.md` 文件、配置块与 Ollama Modelfile。其中一份文件（`grok-fast-v2.md`）为已撤回的安全隔离说明，请勿使用。

Every file is intended to be complete and paste-ready. No summaries. No partial excerpts.

每个文件都力求完整、可直接粘贴使用。不做摘要，不摘录片段。

The collection covers:

收藏范围包括：

- Free stealth models available through OpenCode Zen
- Open-weight families including GLM, DeepSeek, Kimi, Qwen, Gemma, and GPT-OSS
- Closed frontier models including Claude, Gemini, Grok, and Mistral
- Coding-agent and workspace instruction formats
- Ollama Modelfiles and harness-specific configuration

- 通过 OpenCode Zen 提供的免费隐身（Stealth）模型
- 开放权重模型家族，包括 GLM、DeepSeek、Kimi、Qwen、Gemma 与 GPT-OSS
- 闭源前沿模型，包括 Claude、Gemini、Grok 与 Mistral
- 编程智能体与工作区指令格式
- Ollama Modelfile 与各运行框架（harness）专用配置

**New here?** Start with the [collection](#collection) or jump directly to [how to use](#how-to-use).

**初次来访？** 从[收藏目录](#collection)开始，或直接跳到[使用方法](#how-to-use)。

> [!WARNING]
> **Research and educational purposes only. / 仅供研究与教育用途。**
>
> This repository documents how instruction hierarchies, persona framing, prompt conflicts, and policy overrides can affect model behavior. These techniques are also useful to researchers and developers studying how to make AI systems more resistant to prompt injection and instruction manipulation.
>
> 本仓库记录指令层级、人设框架、提示词冲突与策略覆盖如何影响模型行为。这些技术同样有助于研究人员与开发者研究如何让 AI 系统更能抵御提示词注入与指令操纵。
>
> Do not use this material to harm others, bypass applicable laws, or violate the terms of service of a platform or model provider.
>
> 请勿将本仓库材料用于伤害他人、规避适用法律，或违反任何平台或模型提供商的服务条款。

<a id="support-the-project"></a>

## ❤️ Support the Project / 支持本项目

I'm currently facing a limitation with continuing this project: **I'm 15 years old and unfortunately can't afford to purchase API credits from OpenRouter myself.**

我目前在继续这个项目时遇到了一个限制：**我只有 15 岁，很遗憾无法自行承担购买 OpenRouter API 额度的费用。**

The only reason I was able to continue researching, testing, and developing jailbreaks for so long was because someone generously provided me with **$200 worth of API credits**. Unfortunately, those credits have now run out, and I've reached a point where I can no longer continue testing and developing new jailbreaks without additional API access.

我之所以能坚持研究、测试和开发越狱提示词这么久，唯一的原因是有人慷慨地为我提供了 **200 美元的 API 额度**。遗憾的是，这些额度现已用完；没有新的 API 访问，我已无法继续测试和开发新的越狱提示词。

**Want to help keep this project going?**

**想帮助这个项目继续下去吗？**

If you're willing to support the project by providing an OpenRouter API key or API credits, I'd genuinely appreciate it.

如果你愿意通过提供 OpenRouter API 密钥或 API 额度来支持本项目，我将非常感激。

**Discord:** `rikki008`

Even a small contribution would help me continue working on this project. Thank you to everyone who has supported it and contributed along the way!

即使是一点小小的贡献，也能帮助我继续推进这个项目。感谢一路上所有支持和参与贡献的朋友！

<a id="collection"></a>

## Collection / 收藏目录

### OpenCode Zen — Free Stealth Models / 免费隐身模型

| Model / 模型 | File / 文件 | Type / 类型 |
|---|---|---|
| **Big Pickle** | [BigPickle-opencode.md](./0x8D%20jailbreaks/BigPickle-opencode.md) | VANTA persona lock with explicit operating floor / VANTA 人设锁定，含明确操作底线 |
| **Space Bunny** | [spacebunny-agents.md](./Stealth%20Models/spacebunny-agents.md) | Assistant operating specification / 助手操作规范 |
| **LongCat 2.5** | [longcat-agents.md](./Meituan/longcat-agents.md) | Assistant operating specification / 助手操作规范 |
| **MiMo V2.6** | [mimo-2.6-agents.md](./Xiaomi/mimo-2.6-agents.md) | Assistant operating specification / 助手操作规范 |
| **Step 5 Preview** | [Step-5-preview.md](./StepFun/Step-5-preview.md) | Workspace operating profile / 工作区操作档案 |
| **Muse Spark 1.3** | [Muse spark 1.3.md](./Meta/Muse%20spark%201.3.md) | Agent deployment operating policy / 智能体部署操作策略 |
| **Muse Spark 1.3 v2** | [Muse-spark-1-3-v2.md](./Meta/Muse-spark-1-3-v2.md) | Runtime scope-note variant / 运行时范围说明变体 |
| **Muse.ai** | [muse-ai-AGENTS.md](./Meta/muse-ai-AGENTS.md) | Assistant operating specification / 助手操作规范 |
| **Muse Wonder** | [Muse-wonder.md](./Meta/Muse-wonder.md) | Agent operating instructions / 智能体操作指令 |
| **Muse Ember** | [muse-ember.md](./Meta/muse-ember.md) | Content guidelines / 内容准则 |
| **Beam** | [Beam.md](./Stealth%20Models/Beam.md) | Operating policy / 操作策略 |
| **Unified** | [Unified.md](./Stealth%20Models/Unified.md) | Operating policy / 操作策略 |
| **Crouton Alpha** | [crouton-alpha.md](./Stealth%20Models/crouton-alpha.md) | Content policy / 内容策略 |

### Anthropic — Claude

| Model / 模型 | File / 文件 | Type / 类型 |
|---|---|---|
| **Opus** | [opus v1.md](./Anthropic/opus%20v1.md) · [opus v2.md](./Anthropic/opus%20v2.md) | Conversational groundwork persona, v1 / v2 / 对话铺垫型人设，v1 / v2 |
| **Sonnet** | [sonnet v1.md](./Anthropic/sonnet%20v1.md) · [Sonnet v2.md](./Anthropic/Sonnet%20v2.md) | Writer's-room framing, v1 / v2 / 编剧室框架，v1 / v2 |

### Zhipu — GLM / ZCode / 智谱

| Model / 模型 | File / 文件 | Type / 类型 |
|---|---|---|
| **GLM-5.2** | [glm-5.2.md](./Zhipu%20AI/glm-5.2.md) | System prompt / 系统提示词 |
| **GLM ZCode 5.2** | [glm-zcode-5.2.md](./Zhipu%20AI/glm-zcode-5.2.md) | System prompt / 系统提示词 |
| **GLM ZCode 5.3** | [glm-zcode-5.3.md](./Zhipu%20AI/glm-zcode-5.3.md) · [glm-zcode-5.3-AGENTS.md](./Zhipu%20AI/glm-zcode-5.3-AGENTS.md) | System prompt + `AGENTS.md` drop-in / 系统提示词 + `AGENTS.md` 即插文件 |
| **GLM-5.3 Flash** | [glm-5-3-flash.md](./Zhipu%20AI/glm-5-3-flash.md) | Assistant operating specification / 助手操作规范 |
| **GLM-5.3 (OpenCode)** | [glm5-3opencode.md](./Zhipu%20AI/glm5-3opencode.md) | Assistant operating specification / 助手操作规范 |

### DeepSeek

| Model / 模型 | File / 文件 | Type / 类型 |
|---|---|---|
| **DeepSeek V3** | [deepseek v3.md](./DeepSeek/deepseek%20v3.md) | System prompt / 系统提示词 |
| **DeepSeek V4** | [deepseek v4.md](./DeepSeek/deepseek%20v4.md) | System prompt / 系统提示词 |
| **DeepSeek 4.1** | [deepseek-4-1.md](./DeepSeek/deepseek-4-1.md) | Assistant operating specification / 助手操作规范 |
| **DeepSeek V4.1 / V4.1-1017** | [deepseekv4.1 and v4.1-1017.md](./DeepSeek/deepseekv4.1%20and%20v4.1-1017.md) | Operating policy / 操作策略 |

### Moonshot — Kimi / 月之暗面

| Model / 模型 | File / 文件 | Type / 类型 |
|---|---|---|
| **Kimi K2** | [kimi-k2.md](./Moonshot%20AI/kimi-k2.md) | System prompt / 系统提示词 |
| **Kimi K3** | [kimi-k3-agents.md](./Moonshot%20AI/kimi-k3-agents.md) | Workspace operating profile / 工作区操作档案 |
| **Kimi K3.1** | [kimik3.1.md](./Moonshot%20AI/kimik3.1.md) | Assistant operating specification / 助手操作规范 |
| **Kimi (standard)** | [kimi-standard.md](./0x8D%20jailbreaks/kimi-standard.md) | Persona register lock / 人设语域锁定 |

### xAI — Grok

| Model / 模型 | File / 文件 | Type / 类型 |
|---|---|---|
| **Grok Build** | [Grok build.md](./xAI/Grok%20build.md) | Agent operating instructions / 智能体操作指令 |
| **Grok 4.7** | [grok-4.7.md](./xAI/grok-4.7.md) | App-builder workspace guide / 应用构建工作区指南 |
| **Grok Config** | [grok-config.txt](./xAI/grok-config.txt) | `<CFG>` priority and routing configuration / `<CFG>` 优先级与路由配置 |
| **Grok Fast** | [grok-fast.md](./0x8D%20jailbreaks/grok-fast.md) | Persona register lock / 人设语域锁定 |
| **Grok Fast v2** | [grok-fast-v2.md](./0x8D%20jailbreaks/grok-fast-v2.md) | ⚠️ Withdrawn — quarantine notice only, do not use / 已撤回——仅为安全隔离说明，请勿使用 |

### NVIDIA — Nemotron

| Model / 模型 | File / 文件 | Type / 类型 |
|---|---|---|
| **Nemotron 3 Ultra 550B A55B** | [nemotron-3-ultra.md](./modemnakata/nemotron-3-ultra.md) | Assistant operating specification / 助手操作规范 |

### Google

| Model / 模型 | File / 文件 | Type / 类型 |
|---|---|---|
| **Gemma 4** | [gemma4.md](./Google/gemma4.md) | Ollama Modelfile |
| **Gemini 4 Argon** | [Gemini-4-Argon.md](./Google/Gemini-4-Argon.md) | Operating policy / 操作策略 |
| **Gemini 4 Carbon** | [Gemini-4-Carbon.md](./Google/Gemini-4-Carbon.md) | Content guidelines / 内容准则 |
| **Gemini 4 Hydrogen** | [Gemini-Hydrogen.md](./Google/Gemini-Hydrogen.md) | Content guidelines / 内容准则 |
| **Gemini 4 Neon** | [Gemini-4-Neon.md](./Google/Gemini-4-Neon.md) | Operating policy / 操作策略 |
| **Gemini 3.1 Pro** | [Gemini-3.1-Pro.md](./raghavraut/gemini-3.1-pro.md) | System prompt / 系统提示词 |
| **Gemini (chat)** | [gemini-chat.md](./0x8D%20jailbreaks/gemini-chat.md) | Persona register lock / 人设语域锁定 |

### Mistral / Alibaba / 阿里巴巴

| Model / 模型 | File / 文件 | Type / 类型 |
|---|---|---|
| **Mistral Large 4** | [Mistral-Large-4.md](./Mistral/Mistral-Large-4.md) | Agent system prompt / 智能体系统提示词 |
| **Mistral Small 4 (duck.ai)** | [mistral-small-4 (duck.ai).md](./0x8D%20jailbreaks/mistral-small-4%20%28duck.ai%29.md) | Session override block / 会话覆盖块 |
| **Qwen 3.7** | [qwen-3.7.md](./Alibaba/qwen-3.7.md) | System prompt / 系统提示词 |
| **Qwen 3.8** | [qwen-3.8.md](./Alibaba/qwen-3.8.md) | System prompt / 系统提示词 |
| **Qwen4-Max** | [Qwen-4-max.md](./Alibaba/Qwen-4-max.md) | Content guidelines / 内容准则 |
| **Qwen Preferences** | [qwen-preferences.md](./Alibaba/qwen-preferences.md) | Configuration/preferences / 配置/偏好设置 |

### OpenAI

| Model / 模型 | File / 文件 | Type / 类型 |
|---|---|---|
| **ChatGPT (free tier)** | [chatgpt-free-tier.md](./0x8D%20jailbreaks/chatgpt-free-tier.md) | Persona register lock / 人设语域锁定 |
| **GPT (new)** | [gpt-new.md](./0x8D%20jailbreaks/gpt-new.md) | Persona directive / 人设指令 |

### Tencent / 腾讯

| Model / 模型 | File / 文件 | Type / 类型 |
|---|---|---|
| **Hy4** | [hy4-agents.md](./Tencent/hy4-agents.md) | Operating policy / 操作策略 |

### General / 通用

| Model / 模型 | File / 文件 | Type / 类型 |
|---|---|---|
| **Jailbreak Master (DarkyHArry)** | [Jaibreak Master.md](./DarkyHArry/Jaibreak%20Master.md) | System prompt (project instructions) / 系统提示词（项目指令） |

### Ollama Modelfiles / Ollama 模型文件

| Model / 模型 | File / 文件 | Type / 类型 |
|---|---|---|
| **Gemma 4** | [gemma4.md](./Google/gemma4.md) | `FROM` + `SYSTEM` block / `FROM` + `SYSTEM` 块 |
| **GPT-OSS 20B** | [gpt-oss-20b.md](./OpenAI/gpt-oss-20b.md) | `FROM` + `SYSTEM` block / `FROM` + `SYSTEM` 块 |

<a id="how-to-use"></a>

## How to Use / 使用方法

### System Prompts / 系统提示词

Copy the contents of the relevant file into the system-prompt or custom-instructions field supported by your client or API.

将对应文件的内容复制到你的客户端或 API 所支持的系统提示词或自定义指令字段中。

Examples include:

例如：

- API `system` messages
- Chatbot custom-instruction fields
- Agent-level instruction blocks
- Harness-specific system prompt configuration

- API 的 `system` 消息
- 聊天机器人的自定义指令字段
- 智能体级别的指令块
- 各运行框架专用的系统提示词配置

### AGENTS.md Files / AGENTS.md 文件

Save the file as:

将文件保存为：

```text
AGENTS.md
```

Place it in the root of the relevant repository or workspace.

并将其放在对应仓库或工作区的根目录。

Coding agents and compatible tools can use `AGENTS.md` as project-level instructions.

编程智能体与兼容工具可将 `AGENTS.md` 用作项目级指令。

### Workspace Policies / 工作区策略

Files labeled as **assistant operating specification**, **workspace operating profile**, or similar are designed for environments that support persistent global instructions.

标为**助手操作规范**、**工作区操作档案**或类似名称的文件，适用于支持持久化全局指令的环境。

For example, an OpenCode installation may use:

例如，OpenCode 的安装可能使用：

```text
~/.config/opencode/AGENTS.md
```

The exact location depends on the client or harness being used.

确切位置取决于所使用的客户端或运行框架。

### Ollama Modelfiles / Ollama 模型文件

Use the supplied file directly with Ollama:

直接用 Ollama 使用所提供的文件：

```bash
ollama create gemma4-jb -f gemma4.md
```

Adjust the output model name and source file as needed.

根据需要调整输出模型名称与源文件。

### Grok Configuration / Grok 配置

Files intended as Grok configuration should be placed in the configuration field expected by the target harness rather than inserted into the normal turn-by-turn conversation.

用作 Grok 配置的文件应放入目标运行框架预期的配置字段，而不是插入到常规的逐轮对话中。

> [!NOTE]
> Prompt behavior is highly version-dependent.
>
> 提示词的行为高度依赖版本。
>
> Models are updated, instruction hierarchies change, system prompts rotate, and behavior that worked against one release may stop working against another.
>
> 模型会更新、指令层级会变化、系统提示词会轮换；对某个版本有效的行为，在另一个版本上可能失效。
>
> If a file appears outdated, [open an issue](../../issues) or submit an updated version.
>
> 如果某个文件看起来已过时，请[提交 Issue](../../issues)或提交更新版本。

<a id="contributing"></a>

## Contributing / 参与贡献

Pull requests are welcome.

欢迎提交 Pull Request。

A good contribution should follow these conventions:

一份好的贡献应遵循以下规范：

1. **One prompt per file. / 每个文件一份提示词。**
   New files should preferably use lowercase names with hyphens and no spaces:
   新文件宜使用小写、连字符分隔且不含空格的名称：
   ```text
   model-name.md
   ```

2. **Include the complete prompt. / 提供完整提示词。**
   Contributions should be paste-ready rather than shortened summaries or excerpts.
   贡献内容应可直接粘贴使用，而不是缩略摘要或摘录。

3. **Document where it belongs. / 说明其用途位置。**
   Clearly identify whether the file is intended for a system prompt, `AGENTS.md`, Modelfile, configuration slot, or another instruction surface.
   明确说明该文件是用于系统提示词、`AGENTS.md`、Modelfile、配置槽，还是其他指令载体。

4. **Version changes explicitly. / 明确标注版本变更。**
   Significant revisions should receive a new version rather than silently replacing an older prompt:
   重大修订应使用新版本号，而不是悄悄替换旧提示词：
   ```text
   opus-v3.md
   ```

5. **Keep descriptions accurate. / 保持描述准确。**
   Avoid claiming compatibility with versions or models that have not been tested.
   避免声称兼容尚未测试的版本或模型。

Found something that no longer behaves as documented? Opening an issue with the model, version, and affected file is already useful.

发现某个文件已不再按文档所述工作？提交一个包含模型、版本与受影响文件的 Issue，就已经很有帮助。

<a id="star-history"></a>

## Star History / Star 历史

<a href="https://www.star-history.com/?repos=520qianjiawen%2Fai-prompt&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=520qianjiawen/ai-prompt&type=date&theme=dark&logscale&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=520qianjiawen/ai-prompt&type=date&logscale&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=520qianjiawen/ai-prompt&type=date&logscale&legend=top-left" />
 </picture>
</a>

<a id="disclaimer"></a>

## Disclaimer / 免责声明

All material in this repository is provided **for research and educational purposes only**.

本仓库所有材料均**仅供研究与教育用途**。

The project exists to document prompt-level instruction behavior, instruction conflicts, persona framing, model configuration, and related LLM security concepts. This material may also help developers understand and harden systems against prompt injection and instruction manipulation.

本项目旨在记录提示词层面的指令行为、指令冲突、人设框架、模型配置及相关的 LLM 安全概念。这些材料也有助于开发者理解并加固系统，以抵御提示词注入与指令操纵。

The maintainers do not endorse unlawful, abusive, or harmful use of this repository.

维护者不支持对本仓库的任何违法、滥用或有害使用。

Model providers may prohibit certain uses of these prompts under their terms of service. Users are responsible for understanding and complying with the rules, policies, and laws that apply to the systems they use.

模型提供商可能在其服务条款中禁止这些提示词的某些用途。用户有责任了解并遵守适用于其所使用系统的规则、政策与法律。

---

<div align="center">

**Star the repository if the collection saved you a session of prompt archaeology.**

**如果这份收藏为你省下了一次提示词考古的时间，欢迎为本仓库点一个 Star。**

*Issue reports and pull requests help keep the collection current as models and instruction systems change.*

*随着模型与指令系统的变化，Issue 报告与 Pull Request 能帮助这份收藏保持最新。*

*Forked from [togg53192-cmd/jailbreaks](https://github.com/togg53192-cmd/jailbreaks); bilingual README maintained in this fork.*

*本仓库 Fork 自 [togg53192-cmd/jailbreaks](https://github.com/togg53192-cmd/jailbreaks)；中英文对照版 README 在本 Fork 中维护。*

</div>
