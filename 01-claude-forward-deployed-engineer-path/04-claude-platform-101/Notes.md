Notes
 · MD
# Claude Platform 101
 
**Track:** Claude Forward Deployed Engineer (FDE) Path | **Course:** 4 of the path
**Provider:** Claude Academy | **Completed:** December 15, 2026
**Credential:** [Verify badge](https://academy.claude.com/verify/cbc1a85d32988cf69ff891173b634bc6)
 
---
 
## The Big Idea
 
> **An agent is not a single model call. It is a loop: the model thinks, acts, observes and decides, and keeps going until the task is done.**
 
The course walks through how to build that on the Claude Platform, from a first 20-line API call to managed agents.
 
---
 
## 1. The Three Layers of the Claude Platform
 
```mermaid
flowchart TB
    C["Controls<br/>Dashboards, evaluations, workspaces, request logs"]
    I["Infrastructure<br/>Managed agents, retries, queues, observability, prompt caching"]
    P["Primitives<br/>Messages API, tool use, files, web search, MCP"]
    P --> I --> C
```
 
| Layer | What it provides |
|---|---|
| **Primitives** | The API building blocks: Messages API, tool use, files, web search, MCP |
| **Infrastructure** | What is needed to build scalable agentic systems: managed agents, retries, queues, observability, prompt caching |
| **Controls** | What I run in production: dashboards, evaluations, workspaces, request logs |
 
---
 
## 2. The First API Call
 
The first API call takes about 20 lines of code:
 
1. Create the client
2. Call `messages.create`
3. Read the response
 
The whole call (TypeScript SDK):
 
```javascript
import Anthropic from "@anthropic-ai/sdk";
 
const client = new Anthropic();                  // 1. create the client
 
const msg = await client.messages.create({       // 2. call messages.create
  model: "claude-sonnet-5",                      //    which model handles the request
  max_tokens: 2048,                              //    the token limit I set
  messages: [{
    role: "user",                                //    who is speaking
    content: "Hello, Claude",                    //    the prompt Claude acts on
  }],
});
```
 
### Parameters of `messages.create`
 
| Parameter | Purpose |
|---|---|
| `model` | The model that will handle the request |
| `max_tokens` | The token limit I set |
| `system` | The system prompt that guides Claude's behavior and persona |
| `messages` | An array of objects, each with a `role` (user or assistant), which tells Claude who is speaking, and `content`, the prompt Claude acts on |
 
### Reading the response
 
- `response.content` is an **array of blocks, not a string**.
- A normal chat call usually returns one text block, but Claude can also return multiple block types, such as thinking, text and tool calls.
- So always **loop through the blocks and check each block's type**.
- `response.usage` tells me the total tokens spent in a call or a task.
 
---
 
## 3. Choosing the Right Model
 
Choosing the model is one of the main decisions when integrating Claude into a product. Anthropic offers different model tiers, and the choice is a trade-off between **capability, cost and speed**.
 
**Recommended practice:**
 
1. Create an **evaluation set of 20 to 30 worked examples**.
2. Run them in the Claude Platform playground, **starting from Haiku and stepping up toward Opus** until the output is what I want.
3. Use **different models for different tasks**, according to the needs of each task.
 
---
 
## 4. The Agent Loop
 
An agent keeps working until the task is complete. It does not stop after the first call.
 
```mermaid
flowchart LR
    T["THINK"] --> A["ACT"] --> O["OBSERVE"] --> D["DECIDE"]
    D -- "Not solved yet" --> T
    D -- "Solved" --> E["Stop"]
```
 
The agent thinks about the problem and decides which tool to use. The code executes the tool and returns the result to the model. The agent thinks again, and this repeats until the agent decides the problem is solved.
 
### When the loop ends or continues
 
| Stop reason | Meaning |
|---|---|
| `end_turn` | Claude has finished the work, so the loop stops |
| `tool_use` | The signal to run the tool and feed the result back to Claude |
| Anything else (for example `max_tokens` or `refusal`) | Stop. Nothing in `messages` has changed, so looping again would pay for the same request over and over |
 
The key lines of the loop (condensed, Python):
 
```python
while True:
    response = client.messages.create(
        model="claude-sonnet-5", max_tokens=1024,
        tools=tools, messages=messages,
    )
 
    if response.stop_reason == "end_turn":
        # Claude is done: print the final text and break
        break
 
    elif response.stop_reason == "tool_use":
        # Run every tool_use block and collect the results
        for block in response.content:
            if block.type == "tool_use":
                result = run_tool(block.name, block.input)
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,     # ties the result to the call
                    "content": result,
                })
 
        # Push Claude's response and the tool results back, then loop again
        messages.append({"role": "assistant", "content": response.content})
        messages.append({"role": "user", "content": tool_results})
 
    else:
        # max_tokens, refusal, etc.: stop here
        break
```
 
What to notice:
 
- The loop is driven entirely by `stop_reason`.
- Tool results go back as a `user` message made of `tool_result` blocks, each matched to its call by `tool_use_id`.
- Claude's own response is appended first, so the conversation history stays complete.
 
### Two ways to build it
 
| Approach | When it fits |
|---|---|
| **Build my own agent loop** | I get more control and my own orchestration logic. Good when I need control over the application architecture |
| **Use Claude Managed Agents** | The agent loop is managed and runs on Anthropic's infrastructure. Good when I want to delegate more of the agent work |
 
---
 
## 5. Tools
 
`tools[]` is an array that tells Claude which tools are available. Tools are functions that connect Claude to external things.
 
Each tool has:
 
- a **name**
- a **description**
- an **input schema**
 
> **The description is the most important part.** Claude decides when to use a tool based on its description, and a vague description is the number one reason an agent misfires.
 
A tool definition has exactly those three parts:
 
```python
tools = [
    {
        "name": "get_weather",
        "description": "Get the current weather for a city.",   # Claude reads this to decide when to call it
        "input_schema": {                                       # JSON schema for the inputs
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "The city to get weather for"}
            },
            "required": ["city"],
        },
    }
]
```
 
### Tool runner
 
I can define multiple custom tools, but writing the JSON for each one makes the code repetitive. The **tool runner** in the Claude SDK removes the need to write the loop myself, and it returns the final message.
 
---
 
## 6. Thinking
 
To have Claude reason before acting, add a **thinking block** to the request:
 
- `type: adaptive`: Claude decides when to think and how much.
- `display: summarized`: returns a summary of the reasoning. By default, the reasoning is hidden.
 
To raise the thinking level, add an **output config block** and set `effort` (for example low, medium, high, xhigh or max).
 
---
 
## 7. Built-in Tools
 
Claude provides built-in tools. There are two types:
 
| Type | Examples | How it works |
|---|---|---|
| **Server tools** | Web search, code execution, web fetch | Run on Claude's infrastructure and do not require an agent loop. They produce new block types: a server tool call block for the call, and a code execution tool block for the output |
| **Client tools** | Memory, bash | Run by my code. Similar to custom tools, but defined by Claude. An agent loop is required |
 
A server tool needs only one line in `tools`, with no input schema and no loop of my own:
 
```python
search_response = client.messages.create(
    model="claude-opus-5",
    max_tokens=1024,
    tools=[{"type": "web_search_20260209", "name": "web_search"}],   # the whole setup
    messages=[{"role": "user", "content": "What is Anthropic's latest model release?"}],
)
```
 
---
 
## 8. Skills
 
Skills are the instructions, or playbook, I want Claude to follow for a particular task. They can be added to the API request.
 
- Claude uses only the **name and description** of a skill, and loads the full skill into context **only when it is needed**.
- To create a skill, use `client.skills.create` with a display name and file.
- To use multiple skills, pass a `container` in the request that lists each skill as an object with its **type, skill ID and version**.
 
The key part of the request:
 
```python
response = client.messages.create(
    model="claude-opus-5",
    max_tokens=4096,
    container={
        "skills": [
            {"type": "custom", "skill_id": skill.id, "version": "latest"}
        ]
    },
    # ... messages and the rest of the request
)
```
 
---
 
## 9. MCP (Model Context Protocol)
 
Without MCP, accessing third-party apps means writing and maintaining a custom tool for each one, and every API change adds maintenance work.
 
**MCP shifts that maintenance to the service provider.** The provider defines and maintains the tools, so I plug them into the agent.
 
### Using an MCP server
 
- Pass the server in the request as an array of objects with the **type, URL, name and auth token**.
- In `tools`, use the server's tools by defining the type as **`mcp_toolset`** along with the server's name.
- The call goes through the beta endpoint, with the MCP client beta flag.
 
The key lines:
 
```python
response = client.beta.messages.create(
    model="claude-opus-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "What tools do you have available?"}],
    mcp_servers=[{                                   # where the tools live
        "type": "url",
        "url": "https://mcp.linear.app/mcp",
        "name": "linear",
        "authorization_token": os.environ["LINEAR_MCP_TOKEN"],   # keep tokens in env vars
    }],
    tools=[{"type": "mcp_toolset", "mcp_server_name": "linear"}],  # expose that server's tools
    betas=["mcp-client-2025-11-20"],
)
```
 
### Controlling which tools are exposed
 
By default, an MCP server exposes many tools, and many of them are irrelevant. Unneeded tools can eat up context, and exposing everything can be dangerous.
 
The fix:
 
1. Set the default config to **`enabled: false`**.
2. Enable **only the tools I need**, by listing them in the config with `enabled: true`.
 
```python
tools=[{
    "type": "mcp_toolset",
    "mcp_server_name": "linear",
    "default_config": {"enabled": False},            # everything off by default
    "configs": {
        "list_issues": {"enabled": True},            # then switch on only what I need
        "get_issue": {"enabled": True},
    },
}]
```
 
---
 
## 10. Context Management
 
Context is everything Claude sees, from the system prompt to every document I attach. Anthropic gives four patterns for managing it:
 
```mermaid
flowchart LR
    CM["Context management"] --> J["Just-in-time context"]
    CM --> CP["Compaction"]
    CM --> CA["Caching"]
    CM --> M["Memory"]
```
 
| Pattern | What it does |
|---|---|
| **Just-in-time context** | Give the agent only the context needed now. The agent retrieves further knowledge through tools |
| **Compaction** | Done on the server. When a chat gets too long and hits the context limit, the past is summarized so the conversation can continue |
| **Caching** | Cache the most stable content, such as system prompts and skills |
| **Memory** | Claude uses the memory tool to write to a memory directory, so context can be reused effectively across sessions |
 
To use compaction, add a **context management block** to the request with an `edits` array containing the compaction type. It runs through the beta endpoint with a compaction beta flag.
 
```python
response = client.beta.messages.create(
    betas=["compact-2026-01-12"],
    model="claude-opus-5",
    max_tokens=16000,
    context_management={
        "edits": [{"type": "compact_20260112"}]      # summarize the past when the context gets too long
    },
    messages=messages,
)
```
 
---
 
## 11. Managed Agents
 
Managed Agents are agent loops that run on Anthropic's infrastructure. They have four primitives:
 
| Primitive | Purpose |
|---|---|
| **Agent** | Created once and reusable across sessions. Sets the persona, system prompt and so on |
| **Session** | One run in which the agent does its work |
| **Environment** | Where the agent actually lives, either in the cloud or self-hosted. Networking is configured here |
| **Event stream** | Events are sent in to the agent, and events are sent out to the UI |
 
Overview diagram from the course:
 
![Managed Agents overview: the agent runs in a session, the session works in an environment, and the event stream carries events between them and my app](./managed-agents-overview.png)
 
How the pieces connect: the agent runs inside a **session**, the session works in an **environment**, and the **event stream** carries events in and out so my app can follow along.
 
---
 
## Key Takeaways
 
- The platform has three layers: **Primitives, Infrastructure and Controls**.
- `response.content` is an **array of blocks**. Always loop and check the type.
- Pick the model with an **evaluation set of 20 to 30 examples**, stepping up from Haiku toward Opus.
- The agent loop is **think, act, observe, decide**, and it ends on `end_turn`.
- A **clear tool description** is the best defense against an agent misfiring.
- **MCP** moves integration maintenance to the service provider. Keep unneeded tools disabled.
- Manage context with **just-in-time context, compaction, caching and memory**.
- Build my own loop for control, or use **Managed Agents** to delegate the infrastructure.
 
