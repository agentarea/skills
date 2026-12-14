# Bundle folder format (v2)

The platform's parser is strict: an unknown key anywhere is an error that names the file and line, so write only the fields below. `agentarea deploy . --dry-run` is the authority; when this file and the plan disagree, believe the plan.

## agentarea.yaml

The only file with a fixed name and place. Everything else is found by glob.

```yaml
name: acme                     # the bundle's name in the workspace; required
schema_version: 2              # required; the platform reads only 2
display_name: Acme
description: Acme's agents, one folder per function
setup:                         # values asked at deploy, keyed by setup key
  model: {label: Model instance (name or id), required: true}
defaults:                      # only model, reasoning_effort, reasoning_max_tokens, limits
  model: ${setup.model}
  limits: {monthly_usd: 30, run_usd: 2}
agents:      {include: ./*/agents/*.md}
connections: {include: [./*/mcp/*.yaml, ./*/openapi/*.yaml]}
skills:      {include: ./*/skills/*/}
policies:    {include: ./*/policies/*.yaml}
schedules:   {include: ./*/schedules/*.md}
tasks:       {include: ./*/tasks/*.md}
# also: channels, streams, projects; workspace: {policies: {include: ...}}
targets:                       # optional: named workspaces, each with its own setup values
  staging: {workspace: acme-staging}
  prod: {workspace: acme}
```

Keys allowed at the top: `name`, `schema_version`, `display_name`, `description`, `setup`, `defaults`, `targets`, `workspace`, and the sections `agents`, `connections`, `skills`, `policies`, `schedules`, `channels`, `streams`, `tasks`, `projects`. Anything else is refused, including v1's `mcp:` and `openapi:` sections. A file that selects no files and declares no objects is refused.

- `include` / `exclude` take a glob or a list: `*` and `?` stay inside one path segment, `**` crosses segments. `./*/mcp/*.yaml` matches `connections/mcp/x.yaml` and `sales/mcp/y.yaml` alike, which is what makes "one folder per function plus `connections/`" work with one line per section.
- A section with a glob that selects nothing only warns. Every file no include selects gets a WARN issue "ignored: … not deployed" (README, INVENTORY: expected). A file two sections select is an error.
- **Inline objects.** A section may also hold objects by key, beside or instead of `include`: `agents: {pipeline: {instruction: "...", model: ...}}`. The key is the object's name (a `name` inside must equal it). An inline agent's text field is `instruction`; inline schedules and tasks use `prompt`; connections, skills, policies, streams, channels and projects take their file fields. Use files for anything with a real prompt; inline is for a short object.
- `defaults` refuses `skills`, `connections`, `delegates` and `toolsets`: every grant of access is a line in that agent's own file, where a reviewer sees it.
- `setup` field keys: `label` (required), `type` (`string`, `secret`, `number`, `boolean`, `select`), `required`, `help`, `default`, `options`, `min`, `max`. Reference a value as `${setup.<key>}`; pass it with `--set key=value`. The map key is the setup key; a `key:` inside is refused.
- Limits (agent `limits` or `defaults.limits`):
  - `monthly_<cur>` and `run_<cur>`, where `<cur>` is the workspace's billing currency in lower case (`usd`, `eur`, …). Another currency blocks the plan. Each becomes a cap policy per agent (`<agent>-monthly-cap`, `<agent>-run-cap`).
  - `tasks`: how many tasks the agent may start, as a mapping: `per` (the task metadata key whose value owns a count), `max` (a number, or a mapping plan -> number), optional `period` (`month` default, or `forever`), `plan` (the metadata key naming the plan, needed when `max` is a mapping), `message`. It becomes the policy `<agent>-tasks-limit`.
  - An agent's own `limits` overrides a key; `null` drops it. Any other key is refused.

Kinds and file types: agents, schedules and tasks are Markdown with YAML front matter (body = prompt). Connections, policies, channels, streams and projects are YAML. A skill is a directory with `SKILL.md`. An object's key is the `name` inside the file (`[a-zA-Z][a-zA-Z0-9_-]*`), not the file name; a mismatch only warns.

## Bundle v1 and conversion

`schema_version: 1` is v1: separate `mcp:` and `openapi:` sections, agent fields `mcp` / `openapi`, policy targets `tool:mcp:` / `tool:openapi:`. Neither the platform nor `agentarea deploy` accepts it; deploy stops and names the command that converts it.

- `agentarea convert <dir|file>` is the one migration path: it rewrites the folder on disk, for a v1 folder or a v1 bundle file (`schema_version: "0.1.0"`). Commit the result.
- Conversion adds `kind` to each connection, merges the two sections (and an agent's or project's two lists) into `connections`, rewrites policy targets to `tool:conn:`, and sets `schema_version: 2`. It stops with a message when the two kinds share a key (rename one with `renamed_from`) or when the old includes cannot be merged into one section that selects the same files (put each kind's files in its own folder).
- A folder marked `schema_version: 2` that still uses a v1 field is refused, not converted: `mcp:` section, agent field `mcp` / `openapi` ("unknown agent field"), `tool:mcp:` or `tool:openapi:` target.
- The old one-agent layout (`agent.yaml` alone) is no longer read. Move the agent into the current layout: `agentarea init` scaffolds `agentarea.yaml`, and the agent becomes a Markdown file under `agents/`.

## Connections

MCP servers and API connections are one `connections` section. Every file (or inline object) needs `kind: mcp` or `kind: openapi`; both kinds share **one key namespace**, so an MCP server and an API connection cannot have the same `name`. Agents and projects list them in one `connections: [key, …]` field. The folder layout under `connections/` is free (`connections/mcp/`, `connections/openapi/`, or per-function folders); the include globs decide.

**Link what the workspace already has.** This is the normal case for anything connected through OAuth or by hand:

```yaml
# connections/mcp/crm.yaml
kind: mcp
name: crm
display_name: Sales CRM     # the connection's name in the workspace; defaults to name
existing: true
```

The deploy finds the connection by that name among the workspace's connections of that kind, links it, and never creates, updates or deletes it. The plan shows `already exists`; it blocks when the workspace has none under that name, or several. An existing MCP connection takes only `kind`, `name`, `display_name`, `renamed_from` (`catalog`, `json_spec`, `bindings`, `context_secret` are refused). An existing OpenAPI connection also accepts `description`. A connection this bundle created earlier cannot be turned into `existing`; give it a new key.
**Let the bundle create one** when it is a plain catalog server or needs only a key:

```yaml
# connections/mcp/sheets.yaml
kind: mcp
name: sheets
catalog: <catalog id of the server>
bindings:
  Authorization: "${secret.sheets-token}"   # a workspace secret, read each time the server starts
```

MCP fields: `kind`, `name`, `display_name`, exactly one of `catalog` or `json_spec`, `bindings`, `context_secret`, `renamed_from`, `existing`. A `bindings` key is a header for a remote server, an environment variable otherwise; a value is `${secret.<name>}` (the whole value) or something containing `${setup.<key>}`. `context_secret` is one `${setup.<key>}` reference to a `secret` setup field, never the secret itself. Command servers run only with `npx`, `uvx`, `uv`, `python`, `python3`, `node`, `bunx`, `deno`; anything else is `unsupported` and its agents deploy without it. A created server cannot switch between `catalog` and `json_spec` or change transport on redeploy: give it a new key.

OpenAPI connection created by the bundle:

```yaml
kind: openapi
name: billing
display_name: Billing API
base_url: https://api.example.com
spec_url: https://api.example.com/openapi.json   # exactly one of spec_url or spec
headers: {Authorization: "Bearer ${secret.billing-token}"}
```

Fields: `kind`, `name`, `display_name`, `description`, `base_url` (required), exactly one of `spec_url` / `spec`, `headers` / `query` / `variables` (credentials only as `${secret.…}` or `${setup.…}`), `renamed_from`, `existing`. A `${secret.…}` value is copied at deploy time: after rotating the secret, redeploy.

## Skills

```
sales/skills/lead-scoring/SKILL.md      # front matter: name (the key), optional renamed_from
sales/skills/lead-scoring/references/…  # every text file in the directory ships with the skill
```

A skill directory inside another skill directory is an error. Selected with `skills: {include: ./*/skills/*/}`. A skill can also be inline: `source_type` (`content`, `files`, `github`) with `content`, `files` (path -> text) or `source_url` (for `github`). A GitHub skill is not re-imported on redeploy (the plan says `changes_not_applied`).

## Policies

```yaml
# sales/policies/crm-read-only-pipeline.yaml
name: crm-read-only-pipeline
subject: [pipeline]                 # an agent key, a list of keys, or "*" (every agent of the bundle)
target: "tool:conn:crm:update_*"
effect: deny                        # deny | approval | cap | safety
message: The pipeline agent only reads the CRM
```

Fields: `name`, `subject`, `target`, `effect`, `message`, `approvers`, `params` (a mapping, per effect), `priority` (integer), `enabled` (bool, default true), `renamed_from`. `condition` is refused: conditions (CEL) are not evaluated yet.

- A bundle policy only **tightens**, and only for the bundle's agents. `effect: allow` and `subject: workspace` are refused here. Rules for every agent in the workspace go under `workspace: {policies: …}`: no `subject`, `allow` is possible, an extra `billing_currency` (three capital letters; must be the workspace's billing currency when the policy caps spend), and only a workspace admin can deploy them.
- A subject list of several (or `"*"`) becomes one policy per agent, keyed `<name>-<agent>`.
- `approvers: [person@example.com, "user:<id>"]` on an `approval` policy names who approves; each must be a member of the target workspace or the plan blocks. Without it, anyone who may act on the run approves. Not together with `params.approvers`.
- **Connection tool targets** are `tool:conn:<connection name or id>:<tool glob>`, for MCP servers and API connections alike (fnmatch globs: `create_*`, `*`). `tool:mcp:…` and `tool:openapi:…` are refused. Other forms: `tool:agent:<id>` (a delegate), `tool:a2a:<address>`. The connection **name** can deny or require approval, never allow; allowing is a workspace policy that names the connection by **id**. The `agentarea` skill's `references/governance.md` covers effects and enforcement.
- The plan prints each agent's approvals in its row. Read it to confirm the rule landed on the agent you meant.

## Schedules and saved tasks

```markdown
---
name: pipeline-monday
agent: pipeline
cron: "0 9 * * 1"
timezone: Europe/Berlin
enabled: false
---
Monday pipeline review: deals with no movement for 7+ days, one line each, and who should act.
```

- Fields: `name`, `agent`, `task`, `parameters`, `cron`, `timezone`, `on`, `enabled`, `renamed_from`. Either `agent` + a body (the prompt), or `task` with an empty body.
- `task` is the key of a saved task of this bundle, or the name of a saved task that already exists in the workspace (exactly one by that name). With `task`, `agent` may be set but must be the task's own agent. `parameters` go only with `task`.
- Exactly one of `cron` or `on`. `on: {stream: <stream key or workspace stream name>, filter: {…}, conditions: {…}}` runs on stream events; what a stream, filter and conditions mean is in the `agentarea-streams` skill. A schedule cannot switch between `cron` and `on`, or move to another stream, on redeploy: give it a new key.
- Leaving `enabled` out also installs it disabled. Write `enabled: false` anyway so a reader sees the decision.
- A saved task (`tasks/*.md`): `name`, `display_name`, `agent`, optional `parameters`, body = prompt. Deploy saves it, never runs it. Good for a report you also want to run by hand.

## Streams, channels, projects

- **Streams** (`streams/*.yaml`): `name`, `display_name` (cannot change on redeploy), `description`, `sources` (each: `type` the workspace offers, `kind` `webhook` (default) or `poll`, `config`, `credentials` as secret/setup references), `processors` (`code`, `outputs`, `filter`), `forwards` (`outputs`, `filter`). If the workspace already has a stream with that `display_name`, it is reused. Often simpler: point `on.stream` at a stream that already exists in the workspace, by its name. What sources, processors and forwards do: `agentarea-streams`.
- **Channels** (`channels/*.yaml`): `name`, `display_name`, `type` (`telegram` default, or `generic`), `agent`, `bindings` (bot token as secret/setup reference), `prompt` (what the agent is asked per message; default `Handle the incoming message: {{ message_text }}`), `enabled`. Install disabled unless set. Changing `type` on redeploy blocks: give the channel a new key.
- **Projects** (`projects/*.yaml`): group the bundle's `agents`, `connections`, `skills` by key, with `display_name`, `description` and `instructions`.

## Renames

An object is its key. Changing `name` alone creates a new object and leaves the old one `orphaned` (still running). To rename, set `renamed_from: <old key>` in the same file. Every reference (delegates, a schedule's `agent`, a policy's `subject`) follows. Remove `renamed_from` after the rename is deployed. Every kind takes it.

## Which install a deploy updates

After a deploy the CLI writes `.agentarea/deployments.json` (API URL + workspace → install id; no secrets). The next deploy updates that install, even if `name` changed. Commit it so teammates and CI hit the same install. The install is chosen, in order, by:

1. `--into <bundle name or id>`;
2. the environment variable `AGENTAREA_BUNDLE_ID`;
3. the entry in `.agentarea/deployments.json` for this API and workspace.

With none of them, a bundle name that already exists in the workspace is a collision: a terminal is asked whether to deploy into it, anything else fails and says to pass `--into`. A copied folder that keeps `.agentarea/` updates the original bundle, so read the plan's first line.

## What a redeploy does

- Objects the bundle created are updated in place when their file (or a `--set` value they use) changed, and left alone otherwise.
- An agent's tools and skills that the bundle declares (or attached last time) are replaced by the file's list; tools added to the agent in the workspace are kept on current platforms.
- **Deleting a file deletes nothing.** The object shows `orphaned` and keeps running. Archive or disable it by hand.
- Nothing is matched by name: a hand-made agent called the same is not this bundle's, and the deploy creates its own next to it.
- A deploy that fails partway removes what it created; running it again finishes the job. If someone deployed in between, the install refuses ("run deploy again to see the new plan"); a second deploy of the same bundle at the same moment is refused too ("a deploy of this bundle is running").
- Created MCP servers re-discover their tools in the background after each deploy; the server's page shows the result.

## Organization folder (several workspaces)

A root `agentarea.yaml` with `teams:` (instead of sections) deploys several bundle folders, each into its own workspace. Its own `schema_version` is `1` or left out (unlike a bundle's `2`); each team folder's `agentarea.yaml` is a normal v2 bundle. One `agentarea deploy <org> --dry-run`, or `--only-team <team>`. Shared files sit under `shared:` and a team includes them by path. `links:` between teams' agents are printed as `not applied yet`: cross-workspace delegation is not deployed by the folder, so use A2A (`teams-and-a2a.md`). `--target`, `--workspace` and `--into` do not apply to a whole organization (`--into` and `AGENTAREA_BUNDLE_ID` need `--only-team`). `agentarea init --org [dir]` scaffolds one.
