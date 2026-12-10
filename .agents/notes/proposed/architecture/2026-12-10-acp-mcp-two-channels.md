# Agent Note: 生命周期通道用 ACP，能力下发用 MCP

Status: proposed

## Problem

CLI 模式下有两个不同的通道问题需要分别决策：一是如何拉起、恢复、监管外部 Agent（生命周期通道）；二是如何把记忆、任务板、共享 Thread、Artifact 等中台能力给到各个外部 Agent（能力下发通道）。两者都不能依赖某一家厂商的私有接口，否则接入新 Agent 时中台要重写一遍。

## Proposal

采用双通道，对应总体方向笔记中的 AgentBackend 抽象，见 [多 Agent 系统的总体方向](2026-12-10-multi-agent-direction.md)：

**生命周期通道：ACP 为主，厂商原生接口次之，PTY 兜底。**

- 优先 ACP（Agent Client Protocol）：它已是多 Agent 编排项目的事实标准，覆盖会话创建、恢复、流式事件与权限审批。
- 头部厂商用原生接口效果更好时走原生：Claude Agent SDK、codex app-server、各家 RPC 模式。
- 都不支持的用 PTY + 终端注入兜底，能力集允许有损。
- 每个 Assignment 持久化 Backend 类型、版本、外部 Session ID、Workspace 引用；会话恢复方式由各家 adapter 各自实现（claude `--resume`、codex `exec resume` 等），中台不假设统一语义。

**能力下发通道：本地 HTTP MCP server。**

- 中台把 `memory_search / memory_read / memory_write`、`task_read / task_report`、`thread_post / thread_read`、`artifact_put / artifact_get`、`delegate_task` 等做成一个本地 HTTP MCP server，拉起 Agent 会话时注入。
- 凭证按 Assignment 签发：可过期、可吊销、不落盘，URL 或 token 携带 caller 身份；可见范围按 Assignment 在服务端裁剪，权限收窄与幂等由服务端强制，不依赖 Agent 自觉。
- 对不支持注入 MCP 的 Agent，降级为 CLI + SKILL.md（herdr 模式），能力集有损。

## 调研依据

2026-12-10 调研了十个多 Agent 编排项目的源码（非 README），关键证据：

- [t3code](https://github.com/pingdotgg/t3code)：每个 provider 会话注入按 environment/thread/instance/session 四级 scope 的可吊销 credential 的 HTTP MCP endpoint，工具面 `delegate_task` 等，权限收窄服务端强制（[orchestrator-mcp-server.md](https://github.com/pingdotgg/t3code/blob/main/docs/orchestration-v2/orchestrator-mcp-server.md)）。
- [Paseo](https://github.com/getpaseo/paseo)：每个 Agent 会话注入名为 `paseo` 的 MCP server，URL 带 `callerAgentId` 与 bearer token（[runtime-mcp-config.ts](https://github.com/getpaseo/paseo/blob/main/packages/server/src/server/agent/runtime-mcp-config.ts)）。
- [cospan](https://github.com/keli-wen/cospan)：调度动作本身就是 MCP 工具（`cospan_send / wait / continue`），各家 CLI 会话恢复由 driver 封装（[tools.mjs](https://github.com/keli-wen/cospan/blob/master/src/mcp/tools.mjs)、[claude.mjs](https://github.com/keli-wen/cospan/blob/master/src/runtime/drivers/claude.mjs)）。
- [Antumi](https://github.com/flyhero/antumi)：记忆、团队、委派都做成本机 MCP 工具组（`mcp-memory-tools`、`mcp-task-call-tools` 等，[packages/core/src](https://github.com/flyhero/antumi/tree/main/packages/core/src)）。
- [herdr](https://github.com/herdrdev/herdr)：反例，用 `herdr` CLI + [SKILL.md](https://github.com/herdrdev/herdr/blob/master/skills/herdr/SKILL.md) 协调，无 schema 校验与服务端鉴权。
- [Kettu](https://github.com/KettuAI/Kettu)、[Orca](https://github.com/stablyai/orca)、[codeg](https://github.com/spacering-net/codeg)、[multica](https://github.com/multica-ai/multica)：生命周期接入均以 ACP 与厂商原生通道为主（Kettu 的 [AGENTS.md](https://github.com/KettuAI/Kettu/blob/main/AGENTS.md)、Orca 的 [agent-launch-executor.ts](https://github.com/stablyai/orca/blob/main/src/main/agent-launch/agent-launch-executor.ts)）；无一用 MCP 做生命周期主通道。
- [agent-orchestrator](https://github.com/OrchestratorInc/agent-orchestrator)：Go 后端 adapters + agentlaunch + 独立 mcpserver 模块，同一分层。

## Alternatives considered

- **全部走 MCP**：MCP 是会话内工具协议，不覆盖拉起、恢复、PTY 交互与权限审批；调研中没有任何项目用它做生命周期主通道，被否。
- **全部走 CLI + skill 文档（herdr 模式）**：无 schema 校验、无服务端鉴权、无法按会话吊销，能力边界靠模型自觉读文档；保留为不支持 MCP 的 Agent 的降级路径。
- **自研中台协议**：ACP 与 MCP 已被全部主流 Agent CLI 原生支持，自研协议要求每家额外适配，被否。

## Acceptance criteria

- 至少一家 ACP Agent 与一家原生 SDK Agent 能被拉起、恢复会话并回传结构化事件；PTY 路径能驱动一家不支持前两者的 Agent。
- 外部 Agent 通过注入的 MCP 工具读写三层记忆、读任务简报、提交报告；token 过期或吊销后调用被拒绝。
- 不支持 MCP 注入的 Agent 走 CLI + skill 降级路径，能完成读取任务与提交报告的最小闭环。

## Risks

- ACP 各实现的会话恢复与 fork 能力不齐：以能力探测结果降级（恢复失败显式报错，不静默开新会话）。
- MCP token 泄露面：短有效期加会话绑定，泄露窗口限制在单个 Assignment 生命周期内。
- 降级路径的行为不可审计：降级会话的调用日志由 PTY 侧记录，接受能力有损并显式标注。
