# Agents and models

## What an agent is

A stored definition, not a running process:

| Field | Meaning |
|---|---|
| `name`, `description` | Shown in the UI and to other agents. `name` is unique in the workspace. |
| `instruction` | The agent's job description (system prompt), at most 20,000 characters. Keep it focused; a few thousand characters is usually plenty. |
| `model_id` | A **model instance id** (`models_list_instances`), not a model name. It is null when `client_id` runs the agent on a CLI. |
| `tools` | Typed list of capability entries (below). Required on create; `[]` is fine. |
| `skills` | Skills the agent can activate. Set them in the web app or with REST `skill_ids`. |
| `agent_type` | `stateful` keeps conversation context across runs; `stateless` treats each run on its own. |
| `reasoning_effort` / `reasoning_max_tokens` | Optional reasoning level or token budget the model takes. Set one or the other, never both. |
| `client_id` | A Codex or Claude Code client whose runner executes the tasks on the CLI's subscription. Null runs them on the platform. |

Each run of an agent is a separate execution with its own budget and event log.

## Writing a good instruction

Write it like onboarding a new hire:
- role and goal;
- the inputs it will get;
- what a good result looks like: format, length, where to put it;
- which tools to use for what;
- what to do when information is missing: ask through an input request, or make a reasonable assumption;
- what it must never do.

Specific beats long.

## Tool entries

`tools` is a list of objects discriminated by `type`:

```json
{"type": "connection", "name": "<connection id>", "settings": {"allowed_tools": ["search", "create_issue"]}}
{"type": "code", "name": "agentarea/shell"}
{"type": "agent", "name": "<agent id>"}
```

**Connection entries:**
- A connection entry is an MCP server or an API connection, named by its **connection id**. The type is always `connection`; the kind comes from the connection itself. The old `mcp` / `openapi` types are refused.
- `allowed_tools`: omitted or `null` = all tools, `[]` = **none**, or a list of raw tool names. Items may be `{"tool_name": …, "requires_user_confirmation": true}`.
- Restrict `allowed_tools` to what the job needs.
- An MCP connection must have a **successful** verification. Otherwise the agent silently gets none of its tools (see `connections.md`).
- When a response lists an entry with `missing: true`, the workspace no longer sees that connection and the run skips it.

**Code entries:**
- `code` entries are built-in toolsets, e.g. `agentarea/shell`, `agentarea/streams`, `agentarea/stream_events`, `agentarea/messages`. REST `GET /v1/agents/tools` lists them.
- An agent that should manage streams, wait for outside events, or message people needs the matching toolset (see the `agentarea-streams` skill).

**Agent entries:** `agent` entries delegate to another agent.

**Permission:** configured tools are candidates, not permissions. Policies decide what may run, and some calls may require approval.

## Changing an existing agent

- **Tools:**
  1. `agents_get(agent_id)` to read the current `tools`.
  2. Add, remove or change entries.
  3. `agents_update(agent_id, tools=<full list>)`. The list is **replaced**, not merged.
- **Name, instruction, model, reasoning, client:** `agents_update` with only those fields. Fields you leave out are kept.
- **Skills:** the web app's agent editor, or REST `PATCH /v1/workspaces/<ws>/agents/<id>` with `skill_ids` (also a full replacement), or attach the skill to a project the agent is in.
- **Retire an agent:** `agents_archive`. It stops the agent's triggers and takes no new runs; its past runs stay. `agents_restore` brings it back, but its triggers stay off until enabled again.
- **In a workspace managed by a bundle folder**, change the folder instead (`agentarea-bundle` skill). A hand edit gets overwritten by the next deploy.

## Model layers

- **Catalog:** provider spec → model spec (what exists in the world).
- **Workspace:** provider config (credentials) → model instance (what agents reference).
  - `models_create_instance(provider_config_id, model_spec_id, name)` is the step between configuring a provider and creating a working agent.
- **Platform models:** provider configs managed by AgentArea itself.
  - Visible in every workspace, read-only for tenants, billed to the workspace balance.
  - The one tagged `default` is what new agents start on. Prefer it unless the user wants something specific.
- **Bring-your-own key:** the user creates a provider config with their own key and model instances on it.
  - This is admin-only; prefer entering the key in the web app.
  - Usage is billed by their provider.

**Choosing a model:** cheap and fast for high-volume routine work, stronger models for reasoning-heavy or long agentic tasks. If unsure, start with the default and adjust after looking at results.
