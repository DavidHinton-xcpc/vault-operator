# Vault Operator

**属于你的AI知识库管理员**
<p align="center">
  <img src="docs/public/vault-operator-demo.gif" alt="Vault Operator 在 Obsidian 中的演示：内联操作通过网页来源重写一段文字，然后侧边栏 Agent 将主题转换为带标签的 Canvas 以及相关笔记、会议和人员的基础库" width="820">
</p>

**可以当作chatbot,但不止于chat**。你用自然语言描述一个任务，它会规划、搜索、读取、写入，并汇报结果。每一步操作都可见。每一次写入都需要你的批准。每一次更改都可以一键撤销。**一句话**，如果你需要，它便可以让你的金点子落地开花。

**在这里，没有人是二等公民**。本项目**免费**，**开源**，**本地优先**，**支持调用API**、你现有的 ChatGPT 或 Copilot 订阅，也可以完全离线使用 Ollama 或 LM Studio。**特别的**，我们支持**DeepSeek**
[文档](https://pssah4.github.io/vault-operator) | [从 Obsidian 安装](obsidian://show-plugin?id=vault-operator) | [社区页面](https://community.obsidian.md/plugins/vault-operator)

---

## 用户评价

> "Vault Operator 可能是目前最好的 Obsidian 智能体 AI 插件。"
> *Nick, Buy Me a Coffee*

> "我刚刚发现了你这个出色的插件，对我来说它远不止是一个简单的插件。它是 Obsidian 内部真正的操作中枢。太棒了！"
> *arkham000, GitHub*

> "Vault Operator 是我迄今为止尝试过的最有趣、最强大的 Obsidian 插件之一。Agent 功能、知识库访问和文档处理的组合尤其令人印象深刻。"
> *Stapledon-de, GitHub*

> "喜欢你在 Vault Operator 上的工作。"
> *mikaljrue, Buy Me a Coffee*

> "Vault Operator 插件正是我一直在寻找的。接入 MCP 的能力、对各种模型和提供商的支持、技能和工作流——我非常期待深入使用。希望我不再需要 VS Code + GitHub Copilot 来管理我的知识库了。"
> *Buy Me a Coffee 支持者*

> "我才刚刚开始，但这让我真正有了重新使用 Obsidian 的动力。"
> *hkocam, Buy Me a Coffee（从德语翻译）*

---

## 你能得到什么

**不止于chat。**一个聊天机器人读取你的提示词并给出回答。Vault Operator 运行一个循环：它选择一个操作，在你的知识库上执行，将结果反馈给模型，然后继续，直到任务完成。

- **划线，然后和它聊天。** 就像欧陆字典，但我们不止于Translate。在任何笔记中选择文本，按 Cmd+Shift+I（Windows 和 Linux 上为 Ctrl+Shift+I），或右键选择"内联 AI 聊天"，即可打开一个浮动聊天面板，锚定在所选内容上方。该面板运行与侧边栏相同的 Agent 循环（技能、MCP、记忆），并提供快速操作：查找（知识库搜索，可选网页回退）、重写、翻译、摘要和查找行动项。**注意**，该功能自 v3.0.0 起可用。[聊天界面指南](https://pssah4.github.io/vault-operator/guides/chat-interface)
- **它的回答有理有据，不会无中生有**。我们的agent采用**带块级溯源的来源捕获** ：将 PDF 拖入聊天，即可获得一条来源笔记，其中每个关键声明都链接回原始文档中的**确切段落**。
- **新对话，但它还记得你不吃辣**。我们的agent**跨会话的三层记忆。** 短期会话摘要、可跨重置持久保存的持久化事实，以及描述你写作风格和 Agent 行为偏好的 **"灵魂"档案**。
- **智能查询，不是赛博翻字典。**我们的agent**按含义而非文件名查找笔记**：本地向量索引、全文关键词搜索、通过 Wiki 链接的图谱扩展，以及本地交叉编码器重排序器，结合加权 RRF。
- **Office的好助手。**我们的agent可以**构建 Word 和 Excel 文件，草拟 PowerPoint 演示文稿（PPTX 测试版）** ：将项目笔记转换为 DOCX，将结构化数据转换为 XLSX，或将会议记录转换为 PPTX 草稿。
- **赛博图书管理员将自主维护我们的知识库。**我们的agent可以**运行知识库健康检查** ：发现孤立笔记、断链、缺失的反向链接、弱聚类和过度连接的枢纽节点。每个修复都会创建一个可撤销的检查点。一句话，**我们的每个操作都可以追溯**
- **智能体之间不藏私，支持共享知识库。**我们的项目支持**从 ChatGPT、Claude Desktop 或 Perplexity 使用知识库**： Vault Operator 作为 MCP 服务器运行，因此你的其他 AI 客户端可以读取与 Obsidian 内 Agent 相同的记忆和历史记录。
- **文件权限，朕赐给你的，才是你的。**我们的项目**通过自动批准掌控权限。** 默认失败关闭。按类别切换读取、写入、插件 API、命令、MCP 和网页的权限。敏感文件夹通过 `.obsidian-agentignore` 文件进行门控。一句话，文件创建、修改、删除等权限**朕不给，你不能抢**
- **下一个使用各类插件的，何必是真人？**我们的agent可以**复用 Obsidian 已暴露的功能。** 插件 API 发现功能让 Agent 可以调用已安装的插件（Excalidraw、Dataview、Tasks），而无需重复它们的工作。

---

## 它对知识工作的作用

### 带溯源的来源捕获

将 PDF 或 Markdown 来源拖入聊天并请求导入。Agent 会生成一条整洁的来源笔记，每个关键声明都带有块 ID，因此每条事实都链接回原始文档中的确切段落。

两种方式：

- **`/ingest`** 快速捕获。单次处理。一个来源，一条笔记，大约三分钟。
- **`/ingest-deep`** 深度理解。五步引导式对话：分类与决策、输出模式选择、深度导入来源、撰写理解笔记、设置反向链接。一篇真实研究论文大约需要五到十五分钟。

[深度理解教程](https://pssah4.github.io/vault-operator/tutorials/deep-ingest) | [块级溯源概念](https://pssah4.github.io/vault-operator/concepts/provenance)

### 按含义而非文件名搜索

知识库的本地向量索引，加上全文关键词搜索、通过 Wiki 链接的图谱扩展，以及本地交叉编码器重排序器。问"关于 X 我知道什么？"，Agent 会找到含义相关的笔记，即使它们都不包含你使用的词语。

后台分析还会发现讨论相似主题但彼此之间没有任何 Wiki 链接的笔记对，这样你就能发现从未记录过的关联。

[知识发现指南](https://pssah4.github.io/vault-operator/guides/knowledge-discovery)

### 构建 Word 和 Excel，草拟 PowerPoint（PPTX 测试版）

将项目笔记转换为 Word 文档，将结构化数据转换为 Excel，或将会议记录转换为 PowerPoint 演示文稿草稿。DOCX 和 XLSX 输出干净可靠。PPTX 处于测试版：此版本不支持企业模板克隆，因此请将面向客户的演示文稿视为起点，并手动完成最终调整。

[Office 文档指南](https://pssah4.github.io/vault-operator/guides/office-documents)

### 保持知识库的可导航性

知识库健康检查会审计你的知识图谱，查找孤立笔记、断链、缺失的反向链接、弱聚类、不一致的标签和过度连接的枢纽节点。发现结果附带操作：应用机械修复、与 Agent 展开讨论，或忽略。每个修复都会创建一个可撤销的检查点。

[知识库健康检查指南](https://pssah4.github.io/vault-operator/guides/vault-health)

### 保持控制

Vault Operator 默认失败关闭。写入操作需要你的批准，除非你已为该类别选择自动批准。每个任务都会在影子 Git 仓库（与你自己的 Git 历史分开）中创建检查点。在聊天中点击"撤销所有更改"，文件就会恢复。敏感文件夹通过知识库根目录下的 `.obsidian-agentignore` 文件进行门控。

[安全与控制指南](https://pssah4.github.io/vault-operator/guides/safety-control) | [检查点概念](https://pssah4.github.io/vault-operator/concepts/checkpoints)

---

## 尝试使用

Vault Operator 需要 Obsidian 1.13 或更新版本。

1. **安装。** Obsidian 设置 > 社区插件 > 浏览 > "Vault Operator" > 安装 + 启用。
2. **添加提供商。** 设置 > Vault Operator > 提供商 > 提供商 > "+ 添加提供商"。一个DeepSeek的API key(https://platform.deepseek.com/usage) 就足以尝试所有功能。
3. **打开侧边栏并提问。** "我最常链接的笔记有哪些？"在任何知识库上都能工作。首次运行向导会引导你完成其余设置。

对于语义搜索和导入工作流，还需在 设置 > Vault Operator > 提供商 > 嵌入 中配置嵌入模型（Embedding，不过DeepSeek并不提供这项服务。可以看看阿里系的模型text-embedding系列等）。[快速入门教程](https://pssah4.github.io/vault-operator/tutorials/getting-started) 涵盖了所有步骤。

---

## 文档

完整文档位于 [pssah4.github.io/vault-operator](https://pssah4.github.io/vault-operator)。

面向终端用户：

- [教程](https://pssah4.github.io/vault-operator/tutorials/getting-started)。从首次安装到使用 `/ingest-deep` 进行深度理解的分步指南。
- [指南](https://pssah4.github.io/vault-operator/guides/capabilities)。日常工作的参考。
- [参考](https://pssah4.github.io/vault-operator/reference/tools)。工具、提供商、设置、故障排除。

面向开发者：

- [代码库导览](https://pssah4.github.io/vault-operator/concepts/codebase-tour)。目录结构、阅读顺序、Kilo Code 传承。
- [概念](https://pssah4.github.io/vault-operator/concepts/)。Agent 循环、治理、知识层、记忆系统、MCP 架构。

---

## 从源码构建

```bash
git clone https://github.com/pssah4/vault-operator.git
cd vault-operator
npm install
npm run build
```

然后将仓库根目录下的 `main.js`、`manifest.json` 和 `styles.css` 复制到 `<vault>/.obsidian/plugins/vault-operator/`。在开发过程中如需监视模式并自动部署，将 `.env` 中的 `PLUGIN_DIR` 指向你的测试知识库，然后运行 `npm run dev`。

要求：Obsidian 1.13 或更新版本，仅限桌面端，构建需要 Node.js 18+。

---

## 网络使用与本地能力

Vault Operator 是**本地优先**的。无遥测、无分析、无账户。

该插件在三种情况下会发出网络请求，全部由你控制：

- **LLM API 调用**，发送给你配置的提供商（Anthropic、OpenAI、Google、AWS Bedrock、OpenRouter、Azure、GitHub Copilot OAuth、ChatGPT OAuth、Kilo Gateway、Ollama、LM Studio，或任何兼容 OpenAI 的端点【DeepSeek】）。
- **网页搜索**（可选，默认禁用），当你使用 `web_search` 工具时，会访问 Brave 或 Tavily。（国内可以使用博查，也是通过API key调用）
- **MCP 服务器**，以及可选的远程 MCP 中继（如果你希望与 ChatGPT 或 Claude Desktop 实现跨界面工作流）。

该插件还使用了一些超出标准 Obsidian API 的 Node.js 能力：用于本地知识数据库和 Office 文档管道的文件系统访问、用于检查点的影子 Git、用于 `evaluate_expression` 的沙箱进程生成，以及用于演示文稿渲染的可选 LibreOffice 生成。所有写入操作都限定在知识库路径或插件数据目录内。命令是带有结构化参数的固定二进制文件；Agent 不会从聊天文本构造 shell 命令。

API 密钥通过 Electron 的 `safeStorage` 加密（macOS 上使用系统钥匙串，Windows 上使用凭据管理器，Linux 上使用 libsecret）。在 `safeStorage` 不可用的情况下，密钥会回退为明文插件设置。

---

## 许可证

Apache 2.0。

## 致谢

- [Kilo Code](https://kilocode.ai) 提供架构灵感。
- [Obsidian](https://obsidian.md) 作为平台。
- [sql.js](https://github.com/sql-js/sql.js) 提供 WebAssembly 中的 SQLite，支撑知识层。
- [Hugging Face Transformers.js](https://github.com/huggingface/transformers.js) 提供本地 ONNX 重排序。
- [isomorphic-git](https://isomorphic-git.org) 提供纯 JS 的 Git 检查点。
- [MCP SDK](https://github.com/modelcontextprotocol/typescript-sdk) 提供模型上下文协议。