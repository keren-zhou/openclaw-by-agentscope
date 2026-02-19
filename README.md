# 🐾 OpenClaw

OpenClaw 是一个基于 AgentScope 框架和 FastAPI 构建的智能 AI 助理系统。它采用 ReAct 推理模式，集成了工具调用（Tool）、MCP 协议、技能系统（Skill）、子代理委托（Subagent）等多种能力，支持流式对话和深度研究模式。

## 📸 预览

| 对话 & 工具调用 | 深度研究模式 |
|:---:|:---:|
| ![对话界面](image/image_1.png) | ![深度研究](image/image_2.png) |

---

## 🔧 技术设计

### 整体流程

```
用户输入 → React 前端 → FastAPI (/chat SSE) → ReActAgent 推理循环 → 流式返回
                                                    │
                                                    ├─ 推理 → Qwen3-Max 生成下一步动作
                                                    ├─ 行动 → 调用 Tool / MCP / Subagent
                                                    │          └─ 参考 Skill 流程指南编排工具调用
                                                    └─ 循环 → 直到生成最终文本回复
```

每次用户请求会触发一个完整的 **ReAct 循环**（Reasoning → Acting → Observing → ...），Agent 自主决定是直接回答还是调用工具、分解任务。所有中间过程（文本、工具调用、工具结果、计划状态）通过 **SSE（Server-Sent Events）** 实时推送到前端。

### 模型分工

| 模型 | 角色 | 用途 |
|------|------|------|
| **Qwen3-Max** | 主推理模型 | Agent 核心推理、工具选择、回答生成、联网搜索 |
| **Qwen-Flash** | 压缩模型 | 当上下文超过 20 万字符时，负责压缩历史对话（保留最近 5 轮） |

主模型通过 `OpenAIChatModelCached` 封装，自动为最后一条消息注入阿里云百炼的 **ephemeral cache** 标记，利用上下文缓存减少重复计算、降低延迟和 API 成本。

### Tool — 原子工具

Tool 是 Agent 可直接调用的原子操作，通过 `FLAGS` 字典灵活开关：

| 工具 | 说明 |
|------|------|
| `view_text_file` | 读取文本文件 |
| `write_text_file` | 写入文本文件 |
| `insert_text_file` | 向文件指定位置插入内容 |
| `execute_shell_command` | 执行 Shell 命令 |
| `web_search` | 联网搜索（注入当前时间，启用图文混排） |

工具支持**并行调用**（`parallel_tool_calls=True`），Agent 会识别无依赖关系的工具调用并一次性并发执行。

### Skill — 流程技能

Skill 不同于 Tool。Skill 是一套预定义的 **SOP 流程指南**，存放在 `.agents/skills/` 目录下，每个 Skill 包含一个 `SKILL.md` 文件。

Agent 不会直接"调用" Skill，而是：
1. 根据 Skill 的 name 和 description 判断是否适用
2. 用 `view_text_file` 读取 SKILL.md 了解执行步骤
3. 按照 SKILL.md 的指引，调用 Tool 逐步完成

前端输入 `/` 可弹出技能提示列表，当前内置 3 个 Skill：
- **find-skills** — 发现和安装新技能
- **python-code-review** — Python 代码审查
- **xlsx** — Excel 文件处理

### MCP — 外部服务集成

通过 mcp 集成外部服务，支持两种模式：

| 类型 | 实现 | 连接方式 | 生命周期 |
|------|------|---------|---------|
| **Stateless** | `HttpStatelessClient` | 每次请求独立 | 无状态，即用即走 |
| **Stateful** | `HttpStatefulClient` + `StatefulMCPManager` | 保持 WebSocket/SSE 长连接 | 会话级，5 分钟空闲后自动释放 |

`StatefulMCPManager`（`mcp_session.py`）管理所有有状态 MCP 连接：
- 按 `session_id` 隔离，每个会话有独立的 MCP 客户端池
- 通过 Agent Hook（`pre_reasoning`、`pre_acting` 等）自动续期心跳
- 超时后优雅释放连接，防止资源泄漏

### Subagent — 子代理委托

对于复杂的多步任务，主 Agent 可以调用 `subagent_tool` 将任务委托给一个独立的子 Agent：
- 子 Agent 拥有独立的 Memory 和 MCP 会话
- 继承主 Agent 的所有 Tool 和 Skill 能力
- 执行过程通过 `ToolResponse` 流式返回给主 Agent
- 执行完成后自动清理 MCP 连接

### 深度研究模式（Planning）

启用深度研究后，Agent 会创建 `PlanNotebook`，自动将复杂任务分解为子任务并逐步执行：

```
用户: "请给我制定一个上海3日游攻略"

Agent 分解为:
├── ✓ 整合现有攻略信息
├── ✓ 设计3日行程
├── ⟳ 补充美食与住宿建议
└── ○ 生成最终攻略文档
```

计划状态（`todo` / `in_progress` / `done` / `abandoned`）通过 SSE 实时推送，前端右侧面板动态展示。

### 会话持久化

- 使用 `JSONSession` 将对话历史保存到 `sessions/` 目录
- 按 `session_id` 隔离，支持断线恢复
- 结合 `CompressionConfig`，超长对话自动压缩

---

## 🚀 快速开始

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

### 2. 配置环境变量

```bash
# 必需
export DASHSCOPE_API_KEY="your_api_key"

# 可选（启用浏览器 MCP 时）
export AGENTRUN_BROWSER_API_KEY="your_browser_api_key"
```

### 3. 启动

```bash
python superagent.py
```

---

## 📁 项目结构

```
openclaw/
├── superagent.py          # 后端主程序（FastAPI + ReActAgent + 工具注册）
├── chat.html              # 前端页面（React 单页应用，暗色主题）
├── mcp_session.py         # 有状态 MCP 客户端会话管理
├── .agents/skills/        # Agent 技能目录
│   ├── find-skills/       #   技能发现
│   ├── python-code-review/#   Python 代码审查
│   └── xlsx/              #   Excel 处理
├── sessions/              # 会话持久化（自动生成）
├── requirements.txt
└── README.md
```

---

## 👤 作者

**KerenZhou (周珂任)**
