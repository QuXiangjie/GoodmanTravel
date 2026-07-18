# PayPal Agent Toolkit — Developer INDEX

Compiled 2026-07-18 from `github.com/paypal/agent-toolkit` @ `main` (verbatim raw source)
plus `docs.paypal.ai`. Companion to [`README.md`](./README.md) in this folder.

> ## ⚠️ STALENESS — READ FIRST
>
> | Artifact | Version | Date | Age |
> |---|---|---|---|
> | Repo `main` last commit | `b4da285e` "MCP code Deleted: Moved MCP server code to separate repo (#76)" | **2025-11-21** | ~8 mo |
> | Last functional change | `1df21a62` v1.8.0 bump | 2025-09-15 | ~10 mo |
> | npm `@paypal/agent-toolkit` | **1.8.0** | 2025-09-15 | ~10 mo |
> | PyPI `paypal-agent-toolkit` | **1.8.0** | 2025-09-15 | ~10 mo |
> | npm `@paypal/mcp` (separate pkg) | **1.8.1** | 2025-10-28 | ~9 mo |
> | docs.paypal.ai pages | — | lastmod **2026-07-16** | current |
>
> **The docs site is actively maintained; the SDK repo is not.** Where they disagree, the
> **source is right and the docs are wrong** — see §3 and §9. Pinned deps
> (`crewai==0.76.2`, `langchain==0.3.23`, `openai==1.66.0`, `openai-agents==0.0.2`) are all
> ~1 year old and will likely fight modern installs. Budget time for dependency resolution.

---

## 1. Navigation index

### Documentation URLs

| Topic | URL |
|---|---|
| Agent toolkit quickstart (**primary**) | https://docs.paypal.ai/developer/tools/ai/agent-toolkit-quickstart |
| Agent tools reference (full catalog) | https://docs.paypal.ai/developer/tools/ai/agent-tools-ref |
| AI intro / landing | https://docs.paypal.ai/developer/tools/ai/ai-intro |
| LLM integration | https://docs.paypal.ai/developer/tools/ai/llm-integration |
| MCP server quickstart | https://docs.paypal.ai/developer/tools/ai/mcp-quickstart |
| Prompt best practices | https://docs.paypal.ai/developer/tools/ai/prompt-best-practices |
| Full docs index for LLMs | https://docs.paypal.ai/llms.txt |
| Sitemap | https://docs.paypal.ai/sitemap.xml |
| Agentic commerce overview | https://docs.paypal.ai/growth/agentic-commerce/overview |
| Orders v2 integration | https://docs.paypal.ai/growth/agentic-commerce/store-sync/your-api/set-up-your-api/orders-v2-integration |
| Common API errors | https://docs.paypal.ai/developer/how-to/api/troubleshooting/common-errors/overview |
| Rate limiting | https://docs.paypal.ai/developer/how-to/api/rate-limiting |

> **Trick worth keeping:** every page on `docs.paypal.ai` serves clean markdown if you append
> `.md` to the URL — `curl https://docs.paypal.ai/<path>.md`. This bypasses the JS-rendering
> problem that makes normal fetching return only a vague summary.

### Source URLs (canonical — prefer these over docs)

| File | URL |
|---|---|
| Repo root | https://github.com/paypal/agent-toolkit |
| Root README | https://raw.githubusercontent.com/paypal/agent-toolkit/main/README.md |
| PROMPTS.md | https://raw.githubusercontent.com/paypal/agent-toolkit/main/PROMPTS.md |
| TypeScript README | https://raw.githubusercontent.com/paypal/agent-toolkit/main/typescript/README.md |
| Python README | https://raw.githubusercontent.com/paypal/agent-toolkit/main/python/README.md |
| **TS tool registry + `ALL_TOOLS_ENABLED`** | https://raw.githubusercontent.com/paypal/agent-toolkit/main/typescript/src/shared/tools.ts |
| TS `Configuration`/`Context` types | https://raw.githubusercontent.com/paypal/agent-toolkit/main/typescript/src/shared/configuration.ts |
| TS Zod parameter schemas | https://raw.githubusercontent.com/paypal/agent-toolkit/main/typescript/src/shared/parameters.ts |
| TS `PayPalWorkflows` | https://raw.githubusercontent.com/paypal/agent-toolkit/main/typescript/src/ai-sdk/workflows.ts |
| Python tool registry | https://raw.githubusercontent.com/paypal/agent-toolkit/main/python/paypal_agent_toolkit/shared/tools.py |
| Python `Configuration`/`Context` | https://raw.githubusercontent.com/paypal/agent-toolkit/main/python/paypal_agent_toolkit/shared/configuration.py |
| Python order params (Pydantic) | https://raw.githubusercontent.com/paypal/agent-toolkit/main/python/paypal_agent_toolkit/shared/orders/parameters.py |
| TS examples | https://github.com/paypal/agent-toolkit/tree/main/typescript/examples |
| Python examples | https://github.com/paypal/agent-toolkit/tree/main/python/examples |
| Repo tree API | https://api.github.com/repos/paypal/agent-toolkit/git/trees/main?recursive=1 |

### This document

[2. Install](#2-install--prerequisites) · [3. Configuration](#3-configuration-reference) ·
[4. Tool catalog](#4-complete-tool-catalog) · [5. Framework snippets](#5-per-framework-integration-snippets) ·
[6. Env vars](#6-environment-variables) · [7. Workflows](#7-paypalworkflows--all_tools_enabled) ·
[8. PROMPTS.md](#8-promptsmd--voice-intent--tool-mapping) · [9. Gotchas](#9-gotchas-that-will-bite-a-travel-booking-voice-agent)

---

## 2. Install & prerequisites

### TypeScript

```sh
npm install @paypal/agent-toolkit
```

Node **18+** (stated in the docs; the npm package declares **no `engines` field**, so nothing
enforces it).

Per-framework peer installs:

```sh
npm install ai @ai-sdk/openai                        # Vercel AI SDK
npm install @langchain/openai @langchain/langgraph   # LangChain
npm install @aws-sdk/client-bedrock-runtime          # Bedrock
```

Bundled transitively in v1.8.0: `ai@^4.0.23`, `zod@^3.24.2`, `openai@4.86.1`,
`@langchain/core@0.3.6`, `@modelcontextprotocol/sdk@^1.6.1`, `@paypal/paypal-server-sdk@^1.0.0`,
`axios`, `lodash`, `mathjs`, `fast-json-patch`, `@dotenvx/dotenvx`.

> ⚠️ It pins `ai@^4` — **Vercel AI SDK v5 is not supported.** `maxSteps` and `LanguageModelV1`
> in all official snippets are v4-era APIs.

Subpath exports actually published in 1.8.0:

```
@paypal/agent-toolkit/ai-sdk
@paypal/agent-toolkit/openai
@paypal/agent-toolkit/langchain
@paypal/agent-toolkit/bedrock
@paypal/agent-toolkit/mcp
```

> ⚠️ The TS README tells you to import from `@paypal/agent-toolkit/modelcontextprotocol` —
> **that subpath does not exist in the published package.** The published export is `./mcp`.
> (The README line is also broken TypeScript: it uses a curly quote `"` instead of `"`.)

### Python

```sh
pip install paypal-agent-toolkit
```

Python **3.11+** (`requires_python: >=3.11`).

```sh
# Step 1: Create a virtual environment
python -m venv venv

# Step 2: Activate the virtual environment
source venv/bin/activate      # macOS / Linux
# venv\Scripts\activate       # Windows
```

PyPI `requires_dist` — aggressive, pulls LangChain *and* CrewAI tools whether you want them
or not:

```
openai-agents==0.0.2
langchain==0.3.23
crewai-tools==0.13.2
httpx>=0.26.0
requests>=2.31.0
python-dotenv>=1.0.1
pydantic>=2.10
```

Per-framework:

```sh
pip install crewai==0.76.2 crewai-tools==0.13.2 setuptools   # CrewAI
pip install langchain==0.3.23 langchain-openai==0.2.2        # LangChain
pip install boto3==1.39.11                                   # Bedrock
```

---

## 3. Configuration reference

### TypeScript — `typescript/src/shared/configuration.ts` (verbatim)

```typescript
export type Context = {
  merchant_id?: string;
  sandbox?: boolean;
  access_token?: string;
  request_id?: string;
  tenant_context?: any;
  debug?: boolean;
  [key: string]: any;
};

export type Configuration = {
  actions: {
    [product: string]: {
      [action: string]: boolean;
    };
  };
  context?: Context;
};

export function isToolAllowed(
  tool: { actions: { [key: string]: { [action: string]: boolean } } },
  configuration: Configuration
): boolean {
  for (const product in tool.actions) {
    for (const action in tool.actions[product]) {
      if (
        configuration.actions[product] &&
        configuration.actions[product][action]
      ) {
        return true;
      }
    }
  }
  return false;
}
```

### Python — `python/paypal_agent_toolkit/shared/configuration.py` (verbatim)

```python
from typing import Optional, Dict, Any

class Context:

    @classmethod
    def default(cls) -> "Context":
        return cls(sandbox=True)

    def __init__(
        self,
        merchant_id: Optional[str] = None,
        sandbox: Optional[bool] = None,
        access_token: Optional[str] = None,
        request_id: Optional[str] = None,
        tenant_context: Optional[Any] = None,
        source: Optional[str] = None,
        **kwargs: Any
    ):
        self.merchant_id = merchant_id
        self.sandbox = sandbox or False
        self.access_token = access_token
        self.request_id = request_id
        self.tenant_context = tenant_context
        self.source = source or "OPEN-AI"
        self.extra = kwargs

class Configuration:
    def __init__(self, actions: Dict[str, Dict[str, bool]], context: Optional[Context] = None):
        self.actions = actions
        self.context = context
```

### 🔴 Sandbox flag — two landmines in the Python build

1. **`sandbox` defaults to `False` (= PRODUCTION).** `self.sandbox = sandbox or False`.
   Construct `Context()` with no args and you are pointed at **live PayPal**.
   `Context.default()` returns `sandbox=True`, but nothing calls it on the happy path.
2. **`Configuration.Context.default()` is a latent `AttributeError`.** In
   `python/paypal_agent_toolkit/openai/toolkit.py`:
   ```python
   self.context = configuration.context if configuration and configuration.context else Configuration.Context.default()
   ```
   `Configuration` has no `Context` attribute, so the fallback branch crashes rather than
   defaulting.

**→ Always pass context explicitly:** `Configuration(actions={...}, context=Context(sandbox=True))`.
Same discipline in TS: `configuration: { actions: ..., context: { sandbox: true } }`.

### The complete `actions` key map

`actions` is `{ <product>: { <action>: boolean } }`. A tool is enabled if **any** of its
`(product, action)` pairs is `true`. Extracted from the tool registries in both languages:

| Product key | Action keys | Notes |
|---|---|---|
| `invoices` | `create`, `list`, `get`, `send`, `sendReminder`, `cancel`, `generateQRC` | identical both languages |
| `orders` | `create`, `get`, `capture` | `capture` (not `pay`) enables `pay_order` |
| `products` | `create`, `list`, `show`, `update` | `update` is **TS-only** |
| `subscriptionPlans` | `create`, `list`, `show` | |
| `subscriptions` | `create`, `show`, `cancel`, `update` | `update` is **TS-only** |
| `shipment` | `create`, `get`, `update` | ⚠️ **not** `show`/`cancel` |
| `disputes` | `list`, `get`, `create` | `create` enables `accept_dispute_claim` |
| `transactions` | `list` | |
| `insights` | `get` | |
| `plan` | `update` | **TS-only**; singular, separate from `subscriptionPlans` |
| `payments` | `createRefund`, `getRefunds` | **TS-only** |

> 🔴 **The `actions` example in BOTH READMEs and the docs quickstart is wrong.** It contains
> `shipment: { create: true, show: true, cancel: true }`. The real shipment actions are
> `create`/`get`/`update`, so `show` and `cancel` are silently ignored and
> `get_shipment_tracking` + `update_shipment_tracking` are **never enabled** by the documented
> example. That example also omits `subscriptions`, `transactions`, `insights`, `plan` and
> `payments` entirely. **Copy the table above, not the README.**

---

## 4. Complete tool catalog

**TypeScript: 32 tools. Python: 27 tools.** From each language's tool registry `method:` fields.

| Category | Tool | TS | Py | Notes |
|---|---|:--:|:--:|---|
| **Invoices** | `create_invoice` | ✅ | ✅ | |
| | `list_invoices` | ✅ | ✅ | |
| | `get_invoice` | ✅ | ✅ | |
| | `send_invoice` | ✅ | ✅ | |
| | `send_invoice_reminder` | ✅ | ✅ | |
| | `cancel_sent_invoice` | ✅ | ✅ | |
| | `generate_invoice_qr_code` | ✅ | ✅ | |
| **Orders / Payments** | `create_order` | ✅ | ✅ | |
| | `get_order` | ✅ | ❌ | 🔴 Python names it `get_order_details` |
| | `get_order_details` | ❌ | ✅ | 🔴 TS has no such name |
| | `pay_order` | ✅ | ✅ | action key is `orders.capture` |
| | `create_refund` | ✅ | ❌ | **TS-only** |
| | `get_refund` | ✅ | ❌ | **TS-only** |
| **Disputes** | `list_disputes` | ✅ | ✅ | |
| | `get_dispute` | ✅ | ✅ | |
| | `accept_dispute_claim` | ✅ | ✅ | action key is `disputes.create` |
| **Shipment** | `create_shipment_tracking` | ✅ | ✅ | |
| | `get_shipment_tracking` | ✅ | ✅ | |
| | `update_shipment_tracking` | ✅ | ✅ | |
| **Catalog** | `create_product` | ✅ | ✅ | |
| | `list_products` | ✅ | ✅ | docs say `list_product` — docs wrong |
| | `show_product_details` | ✅ | ✅ | |
| | `update_product` | ✅ | ❌ | **TS-only** |
| **Subscriptions** | `create_subscription_plan` | ✅ | ✅ | |
| | `list_subscription_plans` | ✅ | ✅ | |
| | `show_subscription_plan_details` | ✅ | ✅ | |
| | `create_subscription` | ✅ | ✅ | |
| | `show_subscription_details` | ✅ | ✅ | |
| | `cancel_subscription` | ✅ | ✅ | |
| | `update_subscription` | ✅ | ❌ | **TS-only** |
| | `update_plan` | ✅ | ❌ | **TS-only**; product key `plan` |
| **Reporting** | `list_transactions` | ✅ | ✅ | PROMPTS/docs say `list_transaction` — source is plural |
| | `get_merchant_insights` | ✅ | ✅ | |

**Python is missing 5 tools:** `update_product`, `update_subscription`, `update_plan`,
`create_refund`, `get_refund`.

> 🔴 **Refunds do not exist in the Python build.** A travel agent that can't cancel/refund a
> booking is a demo problem. **If refunds are in scope, use TypeScript.**

### Remote-MCP-only tools (not in either SDK)

Available **only via the hosted remote MCP server**, behind feature flag
`x-feature-flags: commerce:true`, and **gift cards only** today — not usable for travel
inventory:

| Tool | Sample prompt |
|---|---|
| `search_product` | "Find available gift cards." / "Show me gift cards that cost less than $50." |
| `create_cart` | "Add a $50 gift card to my cart." |
| `checkout_cart` | "Complete checkout for my current cart using PayPal." |

---

## 5. Per-framework integration snippets

| Framework | TypeScript | Python |
|---|:--:|:--:|
| Vercel AI SDK | ✅ | ❌ **TS-only** |
| OpenAI (Chat Completions / Agents SDK) | ✅ | ✅ |
| OpenAI Assistants API | ❌ | ✅ **Python-only** |
| LangChain | ✅ | ✅ |
| Amazon Bedrock | ✅ | ✅ |
| CrewAI | ❌ | ✅ **Python-only** |
| MCP (toolkit) | ✅ | ❌ **TS-only** |
| `PayPalWorkflows` | ✅ (ai-sdk only) | ❌ **TS-only** |

### 5.1 Vercel AI SDK — TypeScript only

Full runnable example, verbatim from `typescript/examples/ai-sdk/index.ts`. **This is the best
template in the repo** — note it uses `ALL_TOOLS_ENABLED` rather than the broken hand-written
actions object:

```typescript
import {config} from '@dotenvx/dotenvx';
import {openai} from '@ai-sdk/openai';
import {generateText} from 'ai';
import {PayPalWorkflows, PayPalAgentToolkit, ALL_TOOLS_ENABLED} from '@paypal/agent-toolkit/ai-sdk';

const envFilePath = process.env.ENV_FILE_PATH || '.env';
config({path: envFilePath});

const ppConfig = {
    clientId: process.env.PAYPAL_CLIENT_ID || '',
    clientSecret: process.env.PAYPAL_CLIENT_SECRET || '',
    configuration: {
        actions: ALL_TOOLS_ENABLED
    }
}
const paypalToolkit = new PayPalAgentToolkit(ppConfig);
const paypalWorkflows = new PayPalWorkflows(ppConfig)

const systemPrompt = `I am a plumber running a small business. I charge $120 per hour plus 50% tax. ...`;

const llm = openai('gpt-4o');

(async () => {
    const userPrompt = `Customer needed 3 hours of work and had a standard list of parts for replacing a kitchen faucet. Create an order.`

    const orderSummary = await paypalWorkflows.generateOrder(llm, userPrompt, systemPrompt);
    console.log(orderSummary)

    const {text: orderDetails} = await generateText({
        model: openai('gpt-4o'),
        tools: paypalToolkit.getTools(),
        maxSteps: 10,
        prompt: "Retrieve the details of the order with ID: 4A572180UY881681N",
    });
    console.log(orderDetails)
})();
```

Sandbox mode, verbatim from root README:

```typescript
configuration: {
  context: {
    sandbox: true,
  }
}
```

### 5.2 OpenAI

**TypeScript** — verbatim from `typescript/examples/openai/index.ts`. Note the manual
tool-call loop; there is no auto-runner:

```typescript
import { config } from "@dotenvx/dotenvx";
import OpenAI from "openai";
import { PayPalAgentToolkit, ALL_TOOLS_ENABLED } from "@paypal/agent-toolkit/openai";
import type {ChatCompletionMessageParam} from "openai/resources";

const envFilePath = process.env.ENV_FILE_PATH || ".env";
config({path: envFilePath});

const llm = new OpenAI();

const ppConfig = {
    clientId: process.env.PAYPAL_CLIENT_ID || "",
    clientSecret: process.env.PAYPAL_CLIENT_SECRET || "",
    configuration: {
        actions: ALL_TOOLS_ENABLED,
    },
}

const paypalToolkit = new PayPalAgentToolkit(ppConfig);

(async (): Promise<void> => {
    let messages: ChatCompletionMessageParam[] = [
        {
            role: "user",
            content: "Create an PayPal order for $50 for Premium News service.",
        },
    ];

    while (true) {
        const completion = await llm.chat.completions.create({
            model: "gpt-4o",
            messages,
            tools: paypalToolkit.getTools(),
        });

        const reply = completion.choices[0].message;
        messages.push(reply);

        if (reply.tool_calls) {
            const toolMessages = await Promise.all(
                reply.tool_calls.map((tc) => paypalToolkit.handleToolCall(tc))
            );
            messages = [...messages, ...toolMessages];
        }
        else {
            console.log(completion.choices[0].message);
            break;
        }
    }
})();
```

**Python — OpenAI Agents SDK**, verbatim from `python/README.md`:

```python
from agents import Agent, Runner
from paypal_agent_toolkit.openai.toolkit import PayPalToolkit

toolkit = PayPalToolkit(PAYPAL_CLIENT_ID, PAYPAL_SECRET, configuration)
tools = toolkit.get_tools()

agent = Agent(
    name="PayPal Assistant",
    instructions="""
    You're a helpful assistant specialized in managing PayPal transactions:
    - To create orders, invoke create_order.
    - After approval by user, invoke pay_order.
    - To check an order status, invoke get_order_status.
    """,
    tools=tools
)
runner = Runner()

user_input = "Create an PayPal Order for $10 for AdsService"
result = await runner.run(agent, user_input)
```

> ⚠️ These official instructions reference **`get_order_status`**, which is not a real tool in
> either language. The docs quickstart version references **`capture_order`**, also not real.
> Real names: `create_order`, `pay_order`, `get_order_details` (Python) / `get_order` (TS).
> **Fix the instructions string or your agent will hallucinate tool calls.**

### 5.3 LangChain

**TypeScript** — verbatim from `typescript/examples/langchain/index.ts`:

```typescript
import { ChatOpenAI } from '@langchain/openai';
import { PayPalAgentToolkit, ALL_TOOLS_ENABLED} from '@paypal/agent-toolkit/langchain';
import { createReactAgent } from '@langchain/langgraph/prebuilt';

const llm = new ChatOpenAI({ temperature: 0.3, model: 'gpt-4o' });

const paypalToolkit = new PayPalAgentToolkit({
    clientId: process.env.PAYPAL_CLIENT_ID || '',
    clientSecret: process.env.PAYPAL_CLIENT_SECRET || '',
    configuration: { actions: ALL_TOOLS_ENABLED }
});

(async () => {
    const agent = createReactAgent({ llm, tools: paypalToolkit.getTools() });
    const result = await agent.invoke({
        messages: [{ role: "user", content: "Create an PayPal order for $50 for Premium News service." }]
    });
    console.log(result);
})();
```

**Python** — verbatim from the docs quickstart (fullest version, includes `Context(sandbox=True)`):

```python
import os
from langchain.agents import initialize_agent, AgentType
from langchain_openai import ChatOpenAI
from paypal_agent_toolkit.langchain.toolkit import PayPalToolkit
from paypal_agent_toolkit.shared.configuration import Configuration, Context

PAYPAL_CLIENT_ID = os.getenv("YOUR_PAYPAL_CLIENT_ID")
PAYPAL_CLIENT_SECRET = os.getenv("YOUR_PAYPAL_CLIENT_SECRET")

llm = ChatOpenAI(temperature=0.3, model="gpt-4o")

configuration = Configuration(
    actions={
        "orders": {
            "create": True,
            "get": True,
            "capture": True,
        }
    },
    context=Context(
        sandbox=True
    )
)

toolkit = PayPalToolkit(client_id=PAYPAL_CLIENT_ID, secret=PAYPAL_CLIENT_SECRET, configuration=configuration)
tools = toolkit.get_tools()

agent = initialize_agent(
    tools=tools,
    llm=llm,
    agent=AgentType.OPENAI_FUNCTIONS,
    verbose=True
)

if __name__ == "__main__":
    prompt = "Create an PayPal order for $50 for Premium News service."
    result = agent.run(prompt)
    print("Agent Output:", result)
```

### 5.4 Amazon Bedrock

**TypeScript** — verbatim from docs quickstart:

```typescript
import { PayPalAgentToolkit, ALL_TOOLS_ENABLED } from '@paypal/agent-toolkit/bedrock';
import { BedrockRuntimeClient, ConverseCommand, Message } from '@aws-sdk/client-bedrock-runtime';

const ppConfig = {
    clientId: process.env.YOUR_PAYPAL_CLIENT_ID || '',
    clientSecret: process.env.YOUR_PAYPAL_SECRET || '',
    configuration: {
        actions: ALL_TOOLS_ENABLED,
        context: { sandbox: true }
    }
}

const paypalToolkit = new PayPalAgentToolkit(ppConfig);
```

Tool-call handling, verbatim:

```typescript
const reply = response.output?.message;
const toolsCalled = reply.content?.filter(content => content.toolUse);

if (toolsCalled && toolsCalled.length > 0) {
    const toolResults = await Promise.all(
        toolsCalled.map(async (toolBlock) => {
            const toolCall = {
                toolUseId: toolBlock.toolUse.toolUseId,
                name: toolBlock.toolUse.name,
                input: toolBlock.toolUse.input
            };
            const result = await paypalToolkit.handleToolCall(toolCall);
            return { toolResult: { toolUseId: result.toolUseId, content: result.content } };
        })
    );
}
```

**Python** — see `python/README.md` for the full `client.converse` agentic loop using
`BedrockToolBlock` and `toolkit.handle_tool_call(...)`.

### 5.5 CrewAI — Python only

Verbatim from the docs quickstart:

```python
import os
from crewai import Agent, Crew, Task
from paypal_agent_toolkit.crewai.toolkit import PayPalToolkit
from paypal_agent_toolkit.shared.configuration import Configuration, Context

PAYPAL_CLIENT_ID = os.getenv("YOUR_PAYPAL_CLIENT_ID")
PAYPAL_SECRET = os.getenv("YOUR_PAYPAL_CLIENT_SECRET")

toolkit = PayPalToolkit(
    client_id=PAYPAL_CLIENT_ID,
    secret=PAYPAL_SECRET,
    configuration=Configuration(
        actions={"orders": {"create": True, "get": True, "capture": True}},
        context=Context(sandbox=True)
    )
)

agent = Agent(
    role="PayPal Assistant",
    goal="Help users create and manage PayPal transactions",
    backstory="You are a finance assistant skilled in PayPal operations.",
    tools=toolkit.get_tools(),
    allow_delegation=False
)

task = Task(
    description="Create an PayPal order for $50 for Premium News service.",
    expected_output="A PayPal order ID",
    agent=agent
)

crew = Crew(agents=[agent], tasks=[task], verbose=True, planning=True)
result = crew.kickoff()
print(result)
```

### 5.6 MCP

**Local MCP server** — a *separate* npm package `@paypal/mcp`, not this toolkit:

```sh
npx -y @paypal/mcp --tools=all PAYPAL_ACCESS_TOKEN="YOUR_ACCESS_TOKEN" PAYPAL_ENVIRONMENT="SANDBOX"
```

```json
{
   "mcpServers": {
     "paypal": {
       "command": "npx",
       "args": ["-y", "@paypal/mcp", "--tools=all"],
       "env": {
         "PAYPAL_ACCESS_TOKEN": "YOUR_PAYPAL_ACCESS_TOKEN",
         "PAYPAL_ENVIRONMENT": "SANDBOX"
       }
     }
   }
}
```

**Remote MCP server** — hosted, no install. Likely the fastest path to a working demo.

| Environment | Endpoint |
|---|---|
| Sandbox | `https://mcp.sandbox.paypal.com` |
| Production | `https://mcp.paypal.com` |

```json
{
  "mcpServers": {
    "paypal-mcp-server": {
      "command": "npx",
      "args": ["mcp-remote", "https://mcp.sandbox.paypal.com/sse"]
    }
  }
}
```

With a bearer token:

```json
{
  "mcpServers": {
    "paypal-mcp-server": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://mcp.sandbox.paypal.com/sse",
        "--header",
        "Authorization: Bearer <auth_header>"
      ]
    }
  }
}
```

> 🔴 **Transport path conflict — unresolved.** The docs offer streamable HTTP at
> `https://mcp.sandbox.paypal.com/http`, but direct endpoint probes on 2026-07-18 returned
> **404 for `/http`** on both sandbox and production, while `/mcp` and `/sse` returned 401
> (i.e. alive, demanding auth). Prefer **`/sse`** (documented *and* probed alive) or **`/mcp`**.
> Avoid `/http`.

Discovery on `mcp.paypal.com` also advertises full OAuth 2.1 with PKCE and a
`registration_endpoint`, which means Claude Code should be able to do the browser handshake
automatically rather than needing a pasted token:

```sh
claude mcp add --transport http paypal https://mcp.sandbox.paypal.com/mcp
```

Troubleshooting tip, verbatim from the docs: *"If you have trouble connecting after completing
this procedure, try clearing the files that the integration adds to `~/.mcp-auth` by running:
`rm -rf ~/.mcp-auth`"*

> ⚠️ The README's "custom MCP server from the toolkit" snippet is **broken code**: curly quote
> in the import, wrong subpath (`modelcontextprotocol` — use `mcp`), and it references
> `paypalWorkflows`/`llm`/`transactionInfo`/`merchantInfo` which are never defined.

---

## 6. Environment variables

Documented in both READMEs:

- `PAYPAL_ACCESS_TOKEN` — your PayPal access token
- `PAYPAL_ENVIRONMENT` — `SANDBOX` or `PRODUCTION` (defaults to `SANDBOX`)

From `typescript/.env.sample` (verbatim):

```
; The PayPal Client ID and Client Secret in your PayPal Developer Dashboard.
PAYPAL_CLIENT_ID=
PAYPAL_CLIENT_SECRET=

; The PayPal environment to use. Accepted values: 'Sandbox' or 'Production'
PAYPAL_ENVIRONMENT=Sandbox
PAYPAL_LOG_REQUESTS=true
PAYPAL_LOG_RESPONSES=true
```

> ⚠️ **Naming inconsistency across sources.** `.env.sample` says `PAYPAL_CLIENT_SECRET`; the
> docs quickstart says `PAYPAL_SECRET`; the Bedrock docs snippet reads
> `process.env.YOUR_PAYPAL_CLIENT_ID` (the *placeholder* used as a variable name). Also note
> **the SDK takes `clientId`/`clientSecret` as constructor arguments — it does not read these
> env vars for you.** Pick one convention and wire it yourself.
>
> ⚠️ **Casing conflict:** `.env.sample` uses `PAYPAL_ENVIRONMENT=Sandbox`, MCP configs use
> `"SANDBOX"`, Python internals are lowercase (`ENV_SANDBOX = "sandbox"`). **Prefer the
> explicit `context.sandbox` boolean over the env var.**

Python base URLs (`python/paypal_agent_toolkit/shared/constants.py`, complete file):

```python
SANDBOX_BASE_URL = "https://api-m.sandbox.paypal.com"
LIVE_BASE_URL = "https://api-m.paypal.com"
ENV_SANDBOX = "sandbox"
ENV_LIVE = "live"
```

Python logging, verbatim from `python/README.md` — useful when a voice demo fails on stage:

```python
import logging

logging.basicConfig(
    filename='paypal_agent_toolkit.log',
    level=logging.INFO,
    format='%(asctime)s %(levelname)s %(name)s %(message)s'
)

# To enable debug-level logs (for seeing payloads and headers)
# logging.getLogger().setLevel(logging.DEBUG)
```

---

## 7. `PayPalWorkflows` & `ALL_TOOLS_ENABLED`

### `ALL_TOOLS_ENABLED` — TypeScript only

The READMEs never explain it. Source, verbatim, `typescript/src/shared/tools.ts`:

```typescript
const allActions = tools({}).reduce((acc, tool) => {
  Object.keys(tool.actions).forEach(product => {
    acc[product] = { ...acc[product], ...tool.actions[product] };
  });
  return acc;
}, {} as { [key: string]: { [key: string]: boolean } });

export const ALL_TOOLS_ENABLED = allActions;
```

A computed union of every `(product, action)` pair across all 32 tools, all `true`. Exported
from the `ai-sdk`, `openai`, `langchain` and `bedrock` subpaths.

> 🔴 **There is no `ALL_TOOLS_ENABLED` in the Python package.** It does not exist anywhere in
> the Python tree. Python users must hand-write the `actions` dict — use the table in §3. This
> is undocumented.
>
> ⚠️ For a voice agent spending (sandbox) money, `ALL_TOOLS_ENABLED` is convenient but hands
> the model refunds, dispute acceptance and subscription cancellation. **Scope it down for the
> demo.**

### `PayPalWorkflows` — TypeScript, `ai-sdk` subpath only

Undocumented beyond the constructor snippet. Full source is
`typescript/src/ai-sdk/workflows.ts` (96 lines). Public surface:

```typescript
class PayPalWorkflows {
    readonly toolkit: PayPalAgentToolkit;
    log?: (message: any) => void;

    constructor({ clientId, clientSecret, configuration, log }: {
        clientId: string,
        clientSecret: string,
        configuration: Configuration,
        log?: (message: any) => void
    })

    public async generateOrder(llm: LanguageModelV1, userPrompt: string, systemPrompt: string): Promise<string>
    public async getDisputeDetails(llm: LanguageModelV1, userPrompt: string): Promise<string>
}
```

- `log` defaults to `console.log` and the workflows are **very** chatty — they narrate each
  step. Pass your own `log` to silence or capture it.
- **`generateOrder` is a 4-LLM-call chain**: (1) `generateObject` against
  `createOrderParameters` to build the payload; (2) `generateText` w/ tools to create the order;
  (3) `generateText` w/ tools to fetch details; (4) `generateText` to write a human summary.
  It returns the **summary string**, not the order ID or approval link. For a voice agent that
  needs the approval URL programmatically, call the tools directly instead.
- ⚠️ **Latency:** 4 sequential LLM calls (steps 2–3 with `maxSteps: 10`) is likely **too slow
  for a real-time voice turn.** Use it for a background "confirm booking" step, not in the
  conversational loop.
- ⚠️ The README's MCP snippet shows `generateOrder(llm, transactionInfo, merchantInfo)` — the
  real signature is `(llm, userPrompt, systemPrompt)`.

**No Python equivalent exists.**

---

## 8. PROMPTS.md — voice-intent → tool mapping

Verbatim example prompts from `PROMPTS.md` (`{...}` are placeholders in the original). These
are effectively PayPal's own reference utterances — **aligning your voice intents to these
phrasings measurably cuts tool-selection errors.**

| Tool | Key parameters | Example prompt (verbatim) |
|---|---|---|
| `create_invoice` | `recipient_email`, `items[{name, quantity, unit_price}]` | Create an invoice for {customer_email} including 2 hours of consulting at $150 per hour |
| `list_invoices` | `page?`, `page_size?`, `status?` | List all {status} invoices on page {page} with {page_size} invoices per page |
| `get_invoice` | `invoice_id` | What are the details of invoice {invoice_id}? |
| `send_invoice` | `invoice_id` | Send invoice {invoice_id} to the client |
| `send_invoice_reminder` | `invoice_id` | Send a reminder for invoice {invoice_id} |
| `cancel_sent_invoice` | `invoice_id` | Cancel the sent invoice {invoice_id} |
| `generate_invoice_qr_code` | `invoice_id` | Generate a QR code for invoice {invoice_id} |
| `create_order` | `items[{name, quantity, unit_price}]`, `currency` | Place an order for {quantity} units of '{item_name}' at ${unit_price} each |
| `get_order` | `order_id` | Get details for order {order_id} |
| `pay_order` | `order_id` | Capture payment for order {order_id} |
| `create_refund` | `capture_id`, `amount?`, `currency?` | Process a refund for capture {capture_id} / for Order {order_id} |
| `get_refund` | `refund_id` | Get details for refund {refund_id} |
| `list_disputes` | `status?` | List all {status} disputes |
| `get_dispute` | `dispute_id` | Get details for dispute {dispute_id} |
| `accept_dispute_claim` | `dispute_id` | Accept the dispute with ID {dispute_id} |
| `create_shipment_tracking` | `tracking_number`\*, `transaction_id`\*, `carrier`\*, `order_id?`, `status?` | Add tracking number '{tracking_number}' with carrier '{carrier}' to PayPal order ID - {order_id}. |
| `get_shipment_tracking` | `order_id`\*, `transaction_id?` | Get the tracking number for PayPal order ID - {order_id} |
| `update_shipment_tracking` | `transaction_id`\*, `tracking_number`\*, `status`\*, `carrier?` | Update the shipment tracking info for transaction_id '{transaction_id}' ... |
| `create_product` | `name`\*, `type`\* (`PHYSICAL`\|`DIGITAL`\|`SERVICE`) | Create a new product with the name '{product_name}' of type '{product_type}'. |
| `list_products` | `page?`, `page_size?` | List all products. |
| `show_product_details` | `product_id`\* | Show the details for product id {product_id}. |
| `create_subscription_plan` | `product_id`\*, `name`\*, `billing_cycles[]`\*, `payment_preferences[]`\* | Create a {interval_unit} PayPal subscription plan for product '{product_name}' ... |
| `list_subscription_plans` | `product_id?`, `page?`, `page_size?` | List all subscription plans. |
| `show_subscription_plan_details` | `billing_plan_id`\* | Show the details for plan id {billing_plan_id}. |
| `create_subscription` | `plan_id`\*, `Subscriber{name?, email?}` | Create a subscription for plan id {plan_id} with subscriber name as {subscriber_name} ... |
| `show_subscription_details` | `subscription_id`\* | Show the details for subscription id {subscription_id}. |
| `cancel_subscription` | `subscription_id`\*, `Reason?` | Cancel the subscription id {subscription_id} |
| `update_subscription` | `subscription_id`\*, `fixed_price?`, `shipping_amount?` | Update the subscription with id {subscription_id} ... |
| `list_transaction` | `start_date?` (default 31 days), `end_date?` | Get the list of my transactions for last {days} days. |
| `get_merchant_insights` | `start_date`\*, `end_date`\*, `insight_type`\* (`ORDERS`\|`SALES`), `time_interval`\* | Give me insights on my sales data from 01/01/2025 to 02/01/2025 using daily time intervals. |
| `update_plan` | `plan_id`\*, `description?`, `name?`, … | Update the plan with id {plan_id} to set the name to '{name}' ... |

### Multi-step prompt chains — directly applicable to a booking flow

Verbatim, "Create an online order":

1. `create_order`: Place an order for 2 "Custom Gold Ring" at $450 each (currency USD).
2. `pay_order`: Capture payment for order `{order_id}`.
3. `create_shipment_tracking`: Add tracking 1Z999AA10123456784 with carrier UPS to order `{order_id}`.

Prompt principles, verbatim from prompt-best-practices:

- *"Put the action first ("Create an invoice…"), then supply parameter values in the order the
  tool expects."*
- *"Include every required field, such as `currency` and `invoice_id`. Unclear input can cause
  failure."*
- *"If you want to create a checkout sequence, you might have 3 subtasks: Create order. Pay
  order. Create shipment."*
- *"Begin an analytic request with a statement like 'Think step-by-step before calling the
  tool…'. This can help the agent to avoid making bad calls."*
- *"Never embed card numbers, personal financial information like social security numbers
  (SSNs), passwords, or secrets in prompts. The agent toolkit will reject this information, and
  you might violate the Payment Card Industry Data Security Standard (PCI DSS)."*

---

## 9. Gotchas that will bite a travel-booking voice agent

Ranked by how likely they are to cost hackathon hours.

1. **🔴 `create_order` is USD-only — hard-coded.** TS: `currencyCode: z.enum(['USD'])`.
   Python: `currency_code: Literal["USD"]`. Any non-USD fare fails Zod/Pydantic validation
   *before* hitting PayPal. If demoing international travel, price in USD or bypass the toolkit
   and call Orders v2 directly.

2. **🔴 The real `create_order` schema does NOT match PROMPTS.md or the docs.** Both say line
   items have `unit_price`. The actual TS schema (`typescript/src/shared/parameters.ts`) is:
   ```typescript
   const itemDetails = z.object({
     itemCost: z.number().describe('The cost of each item - upto 2 decimal points.'),
     taxPercent: z.number().describe('The tax percent for the specific item.').default(0),
     itemTotal: z.number().describe('The total cost of this line item.'),
   });

   const lineItem = z.object({
     name: z.string().describe('The name of the item.'),
     quantity: z.number().describe('The item quantity. Must be a whole number.').default(1),
     description: z.string().describe('The detailed item description.').optional(),
   }).merge(itemDetails);

   export const createOrderParameters = (context: Context) => z.object({
     currencyCode: z.enum(['USD']).describe('Currency code of the amount.'),
     items: z.array(z.lazy(() => lineItem)).max(50),
     discount: z.number().default(0).optional(),
     shippingCost: z.number().default(0).optional(),
     shippingAddress: z.optional(shippingAddress.nullable()).default(null),
     notes: z.string().optional().nullable().default(null),
     returnUrl: z.string().optional().default('https://example.com/returnUrl'),
     cancelUrl: z.string().optional().default('https://example.com/cancelUrl')
   });
   ```
   So: `itemCost`/`taxPercent`/`itemTotal` (camelCase in TS, `item_cost`/`tax_percent`/
   `item_total` in Python), max **50** items, and the model must compute `itemTotal` itself.
   **Trust the source, not the docs.**

3. **🔴 `returnUrl`/`cancelUrl` default to `https://example.com/...`.** Set these explicitly or
   your approval redirect goes nowhere. For a voice flow you need a real callback that signals
   "user approved" back to the agent before it calls `pay_order`.

4. **🔴 Python defaults to PRODUCTION.** `sandbox or False`. Always pass `Context(sandbox=True)`.

5. **🔴 Refunds/cancellations are TypeScript-only.** Travel demos love a "cancel my booking"
   moment. **Recommendation: build in TypeScript** — it also has 5 more tools,
   `ALL_TOOLS_ENABLED`, `PayPalWorkflows`, and the Vercel AI SDK path that pairs best with a
   Next.js voice front end.

6. **⚠️ Copy the actions map from §3, not from any README.** The documented example silently
   disables shipment `get`/`update` and omits five product keys.

7. **⚠️ Tool naming drift across languages and docs.** `get_order` (TS) vs `get_order_details`
   (Python); `list_transactions` (source) vs `list_transaction` (docs); `list_products` (source)
   vs `list_product` (docs). Official instruction strings reference `get_order_status` and
   `capture_order`, **neither of which exist.** **Verify against `getTools()` output at runtime
   before writing your system prompt.**

8. **⚠️ Two-phase payment is mandatory.** `create_order` → *user approves at PayPal* →
   `pay_order`. There is no single-shot charge. Design the voice turn-taking around that async
   approval gap — it's the hardest part of a voice payment UX.

9. **⚠️ `PayPalWorkflows.generateOrder` is 4 sequential LLM calls.** Too slow for an
   in-conversation turn. Use raw tools in the voice loop.

10. **⚠️ `ai@^4` pin.** Don't reach for AI SDK v5 idioms; `maxSteps` and `LanguageModelV1` are v4.

11. **⚠️ Consider the remote MCP server for speed.** `https://mcp.sandbox.paypal.com/sse` via
    `mcp-remote` needs zero SDK install and is more recently maintained (`@paypal/mcp` 1.8.1,
    Oct 2025) than the SDK. Trade-off: less programmatic control than embedding the toolkit.

12. **⚠️ Shipment tracking is a poor fit for travel** — it's carrier/tracking-number shaped
    (FEDEX, UPS). There are no travel-specific tools. Model flights/hotels as generic order line
    items and keep Sabre state in your own store.

---

## Verified vs. unverified

**Verified** (read from raw source or raw docs markdown, 2026-07-18): all file paths; complete
tool lists and action keys for both languages; both `Configuration`/`Context` definitions;
`ALL_TOOLS_ENABLED` implementation; `PayPalWorkflows` signatures; `createOrderParameters` in
both languages; all env samples; published npm/PyPI versions and dependency sets; npm subpath
exports; all framework snippets (quoted verbatim); full PROMPTS.md; the docs quickstart /
tools-ref / mcp-quickstart / prompt-best-practices pages.

**Not verified — check before relying on:**

- **Nothing was executed.** No install, no API call, no sandbox transaction. Dependency
  resolution for the pinned versions on Python 3.12/3.13 is untested and is the **top
  suspicion for a lost hour**.
- The `@paypal/mcp` package contents and its `--tools=all` catalog — it lives in a **different
  repo** that was not located. The Nov 2025 commit moved MCP server code out; the new home is
  unnamed in the commit message.
- Remote MCP server auth flow end-to-end, the `commerce:true` feature flag, and whether the
  cart tools have expanded past gift cards.
- `python/CHANGELOG.md` and `typescript/CHANGELOG.md` (exist in the tree, not read).
- Whether `get_merchant_insights` requires special merchant account entitlements.

**First action once credentials work:** connect the MCP server and run `tools/list`. That
resolves the 8-month staleness question definitively and may reveal tools this index doesn't know.
