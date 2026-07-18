# Claude Agent SDK — Index

Backend agent framework for GoodmanTravel. Python + FastAPI.
Docs fetched live 18 July 2026 from https://code.claude.com/docs/en/agent-sdk/overview

## 一句话

**Agent SDK = 把 Claude Code 当成库来用。** 它自带 agent loop、工具执行、上下文管理、session、流式输出 —— 你只写工具函数和 prompt,不用自己写 `while stop_reason == "tool_use"` 循环。

## 装 & 跑

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install claude-agent-sdk        # 需要 Python 3.10+
export ANTHROPIC_API_KEY=sk-ant-...
```

⚠️ 注意:这**不是** `anthropic` 包。两个是不同的库:

| | 包名 | 是什么 |
|---|---|---|
| **Agent SDK** ← 我们用这个 | `claude-agent-sdk` | Claude Code harness,自带工具 + agent loop |
| Client SDK | `anthropic` | 裸 API,tool loop 要自己写 |

别把两个的用法混着写 —— 网上和模型记忆里的例子经常搞混。

## 两个入口,选哪个

```python
# query() —— 一次性任务,自动管理 session
async for message in query(prompt="...", options=ClaudeAgentOptions(...)):
    ...

# ClaudeSDKClient —— 多轮对话,保持上下文  ← GoodmanTravel 用这个
async with ClaudeSDKClient(options=options) as client:
    await client.query("帮我订这趟行程")
    async for message in client.receive_response():
        ...
    await client.query("换个便宜的酒店")   # 上下文还在
```

**我们用 `ClaudeSDKClient`** —— 预算协商本质是多轮对话,`query()` 每次都是新会话,记不住"刚才你说要靠近球场"。

## 自定义工具(核心)

用 `@tool` 装饰器定义,再用 `create_sdk_mcp_server` 打包成**进程内** MCP server —— 不起子进程,就是普通 async 函数:

```python
from claude_agent_sdk import tool, create_sdk_mcp_server, ClaudeAgentOptions

@tool("search_flights", "Search flights via Sabre", {"origin": str, "destination": str, "date": str})
async def search_flights(args: dict) -> dict:
    ...
    return {"content": [{"type": "text", "text": json.dumps(results)}]}

travel = create_sdk_mcp_server(name="travel", version="1.0.0", tools=[search_flights, ...])

options = ClaudeAgentOptions(
    mcp_servers={"travel": travel},
    allowed_tools=["mcp__travel__search_flights", ...],   # 注意命名: mcp__<server>__<tool>
)
```

**工具名格式是 `mcp__<server名>__<工具名>`** —— 写错了工具就是不触发,而且不报错,只是静默不用。这是最容易踩的坑。

`ToolAnnotations` 可以标 `readOnlyHint` / `destructiveHint` —— 搜索类标只读,付款类标 destructive。

## 关键配置 `ClaudeAgentOptions`

```python
@dataclass
class ClaudeAgentOptions:
    system_prompt: str | preset | file
    mcp_servers: dict[str, McpServerConfig]
    allowed_tools: list[str]          # 预批准,不弹权限
    permission_mode: "default" | "acceptEdits" | "plan" | "dontAsk" | "bypassPermissions" | "auto"
    can_use_tool: CanUseTool          # 自定义权限回调
    hooks: dict[HookEvent, list[HookMatcher]]
    thinking: {"type": "adaptive", "display": "summarized"}
    model: str
    resume: str | None                # 续会话
    fork_session: bool
```

⚠️ **默认会加载 `.claude/` 和 `~/.claude/` 的配置**(skills / CLAUDE.md / commands)。服务端跑的时候用 `setting_sources` 限制,否则会把我本机的东西带进去。

⚠️ **内置工具要关掉。** Agent SDK 默认给 Read/Write/Bash/WebSearch 等。GoodmanTravel 不需要文件系统和 shell —— 一个能跑 `Bash` 的旅行 agent 是安全隐患。只放行我们自己的 `mcp__travel__*`。

## 消息类型(前端流式的关键)

```python
AssistantMessage(content=[TextBlock | ToolUseBlock | ThinkingBlock])
ResultMessage(result=..., subtype="success" | "error_during_execution")
SystemMessage(subtype="init", data={"session_id": ...})   # 从这里拿 session_id
```

这正是我们要往前端推的东西:
- `TextBlock` → 聊天面板 / 语音播报
- `ToolUseBlock` → "正在搜航班..." 状态 + 触发地图更新
- `ThinkingBlock` → 可选,展示"agent 在权衡"

## 其他能力

| 能力 | 用途 | 文档 |
|---|---|---|
| **Hooks** | `PreToolUse` / `PostToolUse` 等,拦截、记账、审计 | `/en/agent-sdk/hooks` |
| **Subagents** | `AgentDefinition`,派专项子 agent | `/en/agent-sdk/subagents` |
| **Sessions** | resume / fork / list / rename | `/en/agent-sdk/sessions` |
| **Permissions** | `can_use_tool` 回调,可改写参数或拒绝 | `/en/agent-sdk/permissions` |
| **MCP** | 接外部 MCP server(← Sabre MCP 可以从这里进来) | `/en/agent-sdk/mcp` |
| **Skills** | `.claude/skills/*/SKILL.md` | `/en/agent-sdk/skills` |
| **Interrupt** | `await client.interrupt()` | — |

## 对 GoodmanTravel 特别有用的三点

1. **`ToolUseBlock` 天然适合驱动 UI。** 地图更新不需要额外协议 —— agent 调 `update_map`,后端从消息流里捞出来推给前端。
2. **`can_use_tool` 是预算闸门。** 付款工具在这里拦一道:超预算就 `PermissionResultDeny`,逼 agent 回来跟用户商量。这比在 prompt 里写"记得检查预算"可靠得多。
3. **Sabre 有官方 MCP server**(`mcp2.cert.sabre.com/mcp`)。Agent SDK 的 `mcp_servers` 可以直接接 —— 也许根本不用手写航班工具。**这是开工前第一个该验证的事。**

## 官方链接

- Overview: https://code.claude.com/docs/en/agent-sdk/overview
- Python 参考: https://code.claude.com/docs/en/agent-sdk/python
- Quickstart: https://code.claude.com/docs/en/agent-sdk/quickstart
- 示例仓库: https://github.com/anthropics/claude-agent-sdk-demos
- Python SDK 源码: https://github.com/anthropics/claude-agent-sdk-python
- 全站文档索引: https://code.claude.com/docs/llms.txt

## 本机可抄的代码

`~/Developer/Schoolspy/mcp/server.py` —— FastMCP 写的工具服务器(`@mcp.tool` 装饰器 + 独立 `kb.py` 业务模块)。
装饰器写法和 Agent SDK 的 `@tool` 结构几乎一致,**工具分层的组织方式可以直接照搬**:
`server.py` 只做工具声明,业务逻辑放独立模块。

> 没有找到名为 `AgentQ` 的项目 —— 在 `~/Developer` 全盘搜过文件名和内容,无结果。
> 上面这个是我找到的最接近、也确实有参考价值的东西。
