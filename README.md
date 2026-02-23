# 🐾 OpenClaw

OpenClaw 是一个基于 AgentScope 框架和 FastAPI 构建的智能 AI 助理系统。它采用 ReAct 推理模式，集成了工具调用（Tool）、MCP 协议、技能系统（Skill）、子代理委托（Subagent）等多种能力，支持流式对话、图片上传和深度研究模式。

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
                                                    ├─ 推理 → Qwen3.5-Plus 生成下一步动作
                                                    ├─ 行动 → 调用 Tool / MCP / Subagent
                                                    │          └─ 参考 Skill 流程指南编排工具调用
                                                    └─ 循环 → 直到生成最终文本回复
```

每次用户请求会触发一个完整的 **ReAct 循环**（Reasoning → Acting → Observing → ...），Agent 自主决定是直接回答还是调用工具、分解任务。所有中间过程（文本、工具调用、工具结果、计划状态）通过 **SSE（Server-Sent Events）** 实时推送到前端。

### 模型分工

| 模型 | 角色 | 用途 |
|------|------|------|
| **Qwen3.5-Plus** | 主推理模型 | Agent 核心推理、工具选择、回答生成、联网搜索 |
| **Qwen3.5-Plus** | 压缩模型 | 当上下文超过 60 万字符时，压缩历史对话（保留最近 5 轮） |

主模型通过 `OpenAIChatModelCached` 封装，自动为最后一条消息注入阿里云百炼的 **ephemeral cache** 标记，利用上下文缓存减少重复计算、降低延迟和 API 成本。模型支持多模态输入，前端图片以 `ImageBlock`（base64）格式传入。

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

通过 MCP 集成外部服务，在 `session.py` 中统一管理：

| 类型 | 实现 | 连接方式 | 生命周期 |
|------|------|---------|---------| 
| **Stateless** | `HttpStatelessClient` | 每次请求独立 | 无状态，即用即走 |
| **Stateful** | `HttpStatefulClient` / `StdIOStatefulClient` | 保持长连接 | 会话级，空闲后自动释放 |

`MCPWrapper`（`session.py`）管理所有有状态 MCP 连接：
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

启用深度研究后，系统**强制** Agent 创建 `PlanNotebook`，通过注入 `DEEPRESEARCH_PROMPT` 确保 Agent 必须先制定计划再执行：

```
用户: "请给我制定一个上海3日游攻略"

Agent 强制分解为:
├── ✓ 整合现有攻略信息
├── ✓ 设计3日行程
├── ⟳ 补充美食与住宿建议
└── ○ 生成最终攻略文档
```

- Agent **必须先调用 `create_plan`** 分解子任务，不允许跳过
- 每个子任务需多轮搜索，确保信息充分
- 最终输出结构化研究报告
- 计划状态（`todo` / `in_progress` / `done` / `abandoned`）通过 SSE 实时推送，前端右侧面板动态展示
- 终止生成时，Plan 面板自动关闭

### 前端功能

前端为 React 单页应用（暗色主题），核心功能：

- **流式对话** — SSE 实时渲染 Agent 的推理过程和工具调用
- **图片上传** — 支持点击上传、Ctrl+V 粘贴、多图发送，图片以 base64 `ImageBlock` 格式传入 Agent
- **消息排队** — Agent 回复过程中可继续发送新消息，排队消息显示在输入框上方，支持取消
- **深度研究面板** — 右侧实时展示子任务计划和执行状态
- **技能提示** — 输入 `/` 弹出可用 Skill 列表，快速选择
- **中文输入法兼容** — 正确处理 IME 组合输入，回车确认候选词不会误触发送

### 异步架构与请求排队

系统基于 **asyncio 事件驱动**架构，关键并发机制如下：

#### 请求生命周期

```
前端 POST /chat → 创建 AgentRequest（含独立 response_queue）
                    → Session.add_request() 入队
                    → agent_runner 循环取出请求逐个处理
                    → SSE 流式推送到 response_queue → 前端消费
```

#### 后端排队机制

同一个 Session 的多个请求通过 `asyncio.Queue`（`req_queue`）串行排队：

- **`agent_runner`** 是一个常驻的 `while True` 异步循环，通过 `await sess.get_request()` 阻塞等待新请求
- 当 Agent 正在处理请求 A 时，前端可以继续发送请求 B、C
- 请求 B、C 进入 `req_queue` 等待，A 处理完毕后自动消费 B

每个 `AgentRequest` 对象拥有独立的 `response_queue`（`asyncio.Queue`），确保多个请求的 SSE 响应流互不干扰。

#### 请求取消

- 前端调用 `/stop?session_id=x&request_id=y`
- 后端通过 `AgentRequest.cancel()` 取消对应的 `stream_task`（`asyncio.Task.cancel()`）
- Agent 推理循环捕获 `CancelledError`，向前端推送取消事件

#### 会话过期与资源释放

- `GlobalSessionManager` 为每个 Session 启动一个 `validate_session` 协程
- 每 0.1 秒检查 `last_activate` 时间戳，超过 `expires`（默认 60 秒）无活动则自动过期
- 过期时：关闭所有 MCP 连接 → 释放 Sandbox → 从 sessions 字典中移除
- Agent 的每次推理和工具调用都通过 Hook 自动续期（`activate()`）

#### 前端排队

- 用户在等待回复时可继续发消息，新消息进入前端队列（显示在输入框上方）
- 支持 ✕ 取消排队消息
- 当前回复结束后，自动将队首消息"发送"并开始处理

#### 并发安全

- `Session` 的所有状态修改通过 `asyncio.Lock` 保护
- `GlobalSessionManager` 的 session 创建/销毁通过 `manager_lock` 保护
- MCP 连接注册/释放在锁内执行，防止竞态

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

```

### 3. 启动

```bash
python server.py
```

访问 `http://localhost:8000` 即可使用。

---

## 📁 项目结构

```
openclaw/
├── server.py              # FastAPI 路由（/chat, /stop, /get_commands）
├── superagent.py           # ReActAgent 创建、推理循环、SSE 流式输出
├── tools.py                # 工具定义、系统提示词、深度研究指令
├── datamodel.py            # 请求数据模型（ChatRequest, AgentRequest）
├── model.py                # 模型封装（缓存标记、多模态 token 计数）
├── session.py              # 会话管理、请求队列、MCP 连接池
├── chat.html               # 前端页面（React 单页应用，暗色主题）
├── .agents/skills/         # Agent 技能目录
│   ├── find-skills/        #   技能发现
│   ├── python-code-review/ #   Python 代码审查
│   └── xlsx/               #   Excel 处理
├── sessions/               # 会话持久化（自动生成）
├── requirements.txt
└── README.md
```

---

## 👤 作者

**KerenZhou (周珂任)**
