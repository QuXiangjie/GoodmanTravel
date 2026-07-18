# GoodmanTravel — 功能架构

状态:**架构草案,未实现。** 供 Fable 5 细化。
Stack:Python **FastAPI** 后端(Claude Agent SDK)+ **Next.js/React** 前端。

---

## 1. 一个必须先说清的区分

用户列的五件事,**不是同一层的东西**:

| | 是什么 | 归属 |
|---|---|---|
| 查询航班 | agent 调用的工具 | **Tool** |
| 阅读截图 | agent 调用的工具 | **Tool** |
| 发送邮件 | agent 调用的工具 | **Tool** |
| 前端 travelmap | agent 调用的工具(副作用是推 UI) | **Tool** |
| **语音讨论** | **不是工具** | **Channel(传输层)** |

**语音是入口和出口,不是 agent 的一个能力。** Agent 不"调用语音",它接收文本、产出文本;Vocal Bridge 负责在两端做语音↔文本转换。

把语音错当成工具,会导致一个很难拆的耦合:agent 里塞进 TTS 逻辑,然后文字输入的路径没法复用。**同一个 agent 必须同时服务语音和打字两种输入** —— 这也是 demo 的保命设计(语音挂了还能打字)。

---

## 2. 分层

```
┌──────────────────────── 前端 (Next.js) ─────────────────────────┐
│  预算条        TravelMap(SVG)      Chat + 🎙️ Vocal Bridge      │
└───────────▲───────────────▲──────────────────▲─────────────────┘
            │ SSE 事件流     │                  │ HTTP
            │                │                  │
┌───────────┴────────────────┴──────────────────┴─────────────────┐
│                      FastAPI  (Channel 层)                       │
│   POST /api/chat      文字输入                                   │
│   POST /api/voice     Vocal Bridge webhook → 同一条路径          │
│   GET  /api/stream    SSE:把 agent 消息流推给前端                │
│   POST /api/upload    截图上传                                   │
│   GET  /api/voice-token   VB token(key 只在服务端)              │
└───────────────────────────▲─────────────────────────────────────┘
                            │ ClaudeSDKClient
┌───────────────────────────┴─────────────────────────────────────┐
│                    Agent 层 (Claude Agent SDK)                   │
│   system prompt:预算协商人格                                     │
│   can_use_tool:预算闸门(硬拦截)                                │
│   多轮 session:记住"要靠近球场"                                  │
└───────────────────────────▲─────────────────────────────────────┘
                            │ mcp__travel__*
┌───────────────────────────┴─────────────────────────────────────┐
│                          Tool 层                                 │
│  extract_trip │ search_flights │ search_hotels │ check_budget    │
│  update_map   │ compose_reveal │ pay                             │
└───────────────────────────▲─────────────────────────────────────┘
                            │
              Sabre · LandingAI · PayPal
```

---

## 3. 工具清单

每个工具:**做一件事、返回结构化数据、可脱离 agent 单测**。

| 工具 | 输入 | 输出 | 后端 |
|---|---|---|---|
| `extract_trip` | 图片 | `{event, date, city, venue}` | LandingAI ADE |
| `search_flights` | 出发地/目的地/日期/人数 | 航班选项 + 价格 | Sabre Flight Shop Lite |
| `search_hotels` | 城市/入住/退房/人数 | 酒店选项 + 价格 + **rate key** | Sabre Hotel Availability |
| `check_budget` | 已选项 + 预算 | `{total, over_by, alternatives}` | **纯函数** |
| `update_map` | 航线/pin | ack | 副作用:SSE 推前端 |
| `compose_reveal` | 完整行程 | 邮件 HTML | 本地渲染 |
| `pay` | 金额 + 行程 | 订单 ID | PayPal sandbox |

**`check_budget` 是纯函数,必须单测。** 它是整个创意的心脏 —— "超预算多少、有什么替代方案"这个判断错了,协商就变成胡说八道。它不依赖任何网络,没有理由不测。

**`update_map` 不是真工具,是 UI 信号。** Agent 调它 → 后端从消息流捞出 `ToolUseBlock` → SSE 推给前端画航线。这样地图更新和 agent 的思考天然同步,不用另造一套状态同步协议。

---

## 4. 两个核心机制

### 4.1 预算闸门:用代码拦,不用 prompt 求

在 prompt 里写"记得检查预算"是不可靠的 —— 模型会忘。用 `can_use_tool` 回调**硬拦**:

```python
async def budget_gate(tool_name, input_data, context):
    if tool_name == "mcp__travel__pay":
        if total_of(input_data) > BUDGET and not user_approved:
            return PermissionResultDeny(
                message=f"超预算 ${over}。必须先和用户确认。"
            )
    return PermissionResultAllow(updated_input=input_data)
```

Agent 想付款 → 被拒 → 拒绝理由回到它的上下文 → 它只能回头跟用户商量。

**协商行为是架构逼出来的,不是求出来的。** 这是整个设计里最值得讲给评委听的一点。

### 4.2 语音和文字走同一条路

```
🎙️ 语音 ──→ Vocal Bridge ──→ 文本 ─┐
                                    ├──→ 同一个 agent.query(text)
⌨️ 打字 ─────────────────── 文本 ─┘
```

Agent 完全不知道输入是说的还是打的。好处:
- 语音故障时打字仍然可用(**demo 保命**)
- agent 逻辑只写一遍
- 本地开发不用每次都开麦

---

## 5. 语音通道:传输层架构

来源:[How to Build Production-Ready Voice Agents](https://www.freecodecamp.org/news/how-to-build-production-ready-voice-agents/)(freeCodeCamp,vendor-neutral,文中直接点名 Vocal Bridge)。
§4.2 说了"语音和文字走同一条路"这个**原则**;这一节说的是语音那一侧**具体怎么接**。

### 5.1 拓扑:浏览器直连,后端只发 token

```
浏览器 ──WebRTC(音频)──→ Vocal Bridge (SFU)
   │                              │
   │ ①POST /api/voice-token       │ ②data channel: client_action
   ▼                              ▼
FastAPI ──────────────────────→ 前端(画地图/开链接)
   (API key 只在这里)
```

音频**不经过我们的后端**。后端只做两件事:铸 token、跑工具。

> ⚠️ **这和 §2 的分层图有冲突**,必须先定。§2 画的是 `POST /api/voice` webhook —— 语音文本回调到后端,后端再喂 agent。文章的模型是浏览器直连平台。
> 两者的区别不是实现细节,是 agent 到底跑在谁家:
> - **webhook 模型**:agent 是我们的(Claude Agent SDK),VB 只做 STT/TTS —— 预算闸门、session、工具全在我们手里。
> - **直连模型**:agent 跑在 VB 那边(它自己的 LLM),我们只能挂工具 —— **`can_use_tool` 预算闸门就没了**,而那是 §4.1 里整个创意的心脏。
>
> 所以我们**要的是 webhook 模型**(VB 的 "AI agent integration mode",见 README)。§9 验证项 #2 就是在验这个。文章的传输层细节(重连、超时、熔断、client_action)两种模型都适用,下面照收。

### 5.2 延迟预算

| 端到端 | 体感 |
|---|---|
| < ~200ms | 瞬时 |
| 300–500ms | 跟得上 |
| > ~700ms | **坏了** |

链路:麦克风采集 → 网络 RTT → STT → 推理 → **工具调用** → TTS → 播放缓冲。

我们唯一能大幅压的是"工具调用"这一段 —— Sabre 搜索几秒起步,**一次就爆掉整个预算**。这就是 §6 预取不是优化而是必须的量化理由:把 Sabre 挪出实时链路,让 agent 开口时读缓存。

### 5.3 Token 铸造:key 绝不进浏览器

```python
@app.get("/api/voice-token")
async def voice_token():
    async with httpx.AsyncClient() as c:
        r = await c.post(
            f"{VB_URL}/api/v1/token",
            headers={"X-API-Key": VB_API_KEY},   # 只存在于服务端
            json={"participant_name": "Web User"},
        )
    d = r.json()
    return {"rtc_url": d["rtc_url"], "token": d["token"], "expires_in": d["expires_in"]}
```

只回 `rtc_url` / `token` / `expires_in`,不透传平台的其它字段。token 过期 → 前端重新铸一个再连。

### 5.4 连接状态机与重连

`idle → connecting → connected → disconnected`

```js
const delaysMs = [250, 500, 1000, 2000];   // 指数退避
for (const delay of delaysMs) {
  await new Promise(r => setTimeout(r, delay));
  room = await connectOnce();
}
```

连接必须由**用户手势**触发(Start 按钮)—— 否则浏览器大概率拦掉音频播放。这条在 demo 现场会咬人。

### 5.5 工具执行的三道保险

```python
async def run_tool_safely(name, args):
    if name not in ALLOWLIST:      raise ToolError("not_allowed")
    if circuit_open(name):         raise ToolError("circuit_open")
    return await asyncio.wait_for(dispatch(name, args), timeout=2.0)
```

| 保险 | 参数 | 为什么 |
|---|---|---|
| 超时 | 2000ms | 语音里没有"转圈"这回事,卡住就是死寂 |
| 熔断 | 连续 3 次失败 → 打开 10s | 挂掉的 Sabre 不该拖垮每一轮对话 |
| 允许列表 | 白名单 + schema 校验 | 模型不能凭空调出没声明的工具 |
| 幂等 | 按 call id 去重 | **`pay` 必须有** —— 重连重放不能付两次款 |

超时触发时给 agent 一个**结构化失败**(`{"error": "timeout"}`)而不是抛异常 —— 让它能开口说"航班查询有点慢,我先说酒店",而不是整轮哑掉。这和 §8 的降级表是同一件事在不同层的表达。

### 5.6 data channel:agent 驱动前端

结构化消息走 data channel,不走音频:

```json
{ "type": "client_action", "action": "update_map",
  "payload": { "route": ["SFO", "DFW"] }, "id": "action_123" }
```

前端收到后:**允许列表**过滤 action、校验 payload 形状、按 `id` 幂等。

这正好是 §3 里 `update_map` 的落地方式 —— 但注意我们目前的设计是 **SSE**(§10 待定项)。如果最终走 VB webhook 模型,SSE 仍然是对的;只有在直连模型下才需要改用 data channel。**别两套都建。**

### 5.7 该记的指标

连接失败率 · 端到端延迟 · 工具错误率 · 重连频率 · 状态迁移日志(`listening → thinking → speaking → ended`)。

外加限流:`/api/voice-token` 要限流(成本 + 滥用),单通话时长要封顶。黑客松环境下这条优先级低,但 token 端点裸奔一晚上账单会很难看。

---

## 6. 关键时序:一次完整交互

```
用户上传世界杯截图
  └→ extract_trip           "8月3日 达拉斯 决赛"
  └→ 【并行预取】search_flights + search_hotels      ← 关键
  └→ check_budget           "$2180,超 $180"
  └→ agent 开口(语音)     "靠球场的酒店超 $180,
                              20 分钟车程的省 $150,你要哪个?"
  └→ 用户语音回答           "要近的"
  └→ pay → budget_gate 拦   → agent 确认 → 放行
  └→ update_map             航线动画展开
  └→ compose_reveal         惊喜邮件
```

**预取是必须的,不是优化。** Sabre 搜索几秒起步;如果等 agent 开口才搜,语音里会出现一段死寂 —— 这在 demo 里非常致命。截图一解析完就并行预取,agent 开口时结果已在缓存。

---

## 7. 目录结构

```
backend/
  main.py              FastAPI 路由(Channel 层)
  agent.py             ClaudeSDKClient 装配 + system prompt
  gates.py             can_use_tool 预算闸门
  tools/
    __init__.py        create_sdk_mcp_server 汇总
    trip.py            extract_trip
    flights.py         search_flights
    hotels.py          search_hotels
    budget.py          check_budget   ← 纯函数,有测试
    map.py             update_map
    email.py           compose_reveal
    payment.py         pay
  clients/             sabre.py / landingai.py / paypal.py
  tests/test_budget.py
frontend/              Next.js
```

**工具声明与业务逻辑分离** —— 抄 `~/Developer/Schoolspy/mcp/server.py` 的组织方式:`server.py` 只声明工具,逻辑在独立模块。这样工具可以脱开 agent 单独测。

---

## 8. 降级路径

| 挂掉 | 降级 | 优先级 |
|---|---|---|
| 语音 | 聊天框打字 | **最高** —— 绝不让语音故障毁掉 demo |
| ADE | 手填城市/日期 | 高 |
| Sabre | 预存 fixture(仅现场真失败时) | 高 |
| PayPal | 跳过支付,直接出邮件 | 中 |
| 邮件 | 页面渲染(本来就是这么设计的) | — |

---

## 9. 开工前必须验证的三件事 ⚠️

**任何一件失败,这份架构都要改。现在改还来得及。**

| # | 要验证什么 | 失败的话 |
|---|---|---|
| 1 | **Sabre 的 Flight Shop / Hotel Availability 有没有权限** | 整个数据源要换 |
| 2 | **Vocal Bridge 能不能回调后端** | 语音退化成花架子,架构要变 |
| 3 | **Sabre 官方 MCP server 能不能直接挂进 Agent SDK** | 见下 |

第 3 点可能**省掉一半工作量**:Sabre 提供了 MCP server(`mcp2.cert.sabre.com/mcp`),Agent SDK 的 `mcp_servers` 支持直接接外部 MCP。如果能挂通,`search_flights` / `search_hotels` 两个工具都不用自己写。

**这三件事应该在写任何 UI 之前做完。**

---

## 10. 待定 / 需要决策

- **Agent SDK vs 裸 `anthropic` SDK** —— Agent SDK 自带 Claude Code harness(Read/Write/Bash 等),我们一个都不需要,得显式关掉。换来的是 agent loop、session、流式消息、`can_use_tool` 权限钩子。我判断值,但这是可以推翻的决定。
- **模型选择** —— 语音场景延迟敏感,值得测 `claude-opus-4-8` 不同 `effort` 档位。
- **`update_map` 的推送方式** —— SSE 还是 WebSocket。SSE 更简单,单向够用。
