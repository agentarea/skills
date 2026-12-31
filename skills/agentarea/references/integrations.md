# Integrations: connections, skills, secrets, files, clients

## Prefer what exists

Before connecting anything new, check:
- `connections_list`: the MCP servers and APIs already configured. For MCP, look at the verification status.
- `skills_list`
- the spec catalog: `mcp_servers_list_specs(search=…)`

Reusing a verified connection avoids duplicate credentials. `tools_search(query)` finds a tool across every connection that is ready to use.

## Connections (MCP servers and APIs)

Read `connections.md` before creating anything. It covers:
- exact argument shapes for remote/OAuth, API-key, npx/uvx and docker MCP servers, and for OpenAPI APIs;
- credentials;
- discovering tools and checking that it succeeded;
- fixing failed verifications;
- attaching to agents, projects and clients.

## Skills

A skill is a folder with `SKILL.md` and optional helper files. An agent sees each skill's name and description and activates it when relevant, so the description decides whether the skill is ever used. Make the description specific about when to use it. If an agent misses a skill, fix the description; don't tell it the skill's name in every task.

A skill holds how to do the work. Facts about the organization (prices, product, customers, ids) go to workspace files, and rules that hold in every run go to the agent's instruction.

**Ways to create one:**
- **From GitHub:** `skills_import_from_github(github_url)`, where the URL is a repo, a folder (`…/tree/main/skills/<name>`) or a `SKILL.md` blob. When the URL holds several skills you get candidates back; pick one with `skill_name` or set `import_all=true` (at most 10).
- **Inline:** `skills_create(files={"SKILL.md": "...", "references/x.md": "..."})`. Limits: at most 200 files, 5 MB total. For binary helpers, use `skills_create_from_archive(zip_base64)`.

**Ways to edit one:**
- `skills_edit_content(skill_id, files)` replaces the package: it overwrites files by path and deletes files that are not in the new map.
- `skills_edit_metadata` changes only the name and description.

**Where a skill takes effect:** on an agent (web app or REST `skill_ids`), on a project (`projects_add_skill`), or on a client (`clients_add_skill`, privileged).

## Secrets

- `secrets_list` shows names only.
- `secrets_create(name, value)` is admin-only, and the value passes through the chat. Prefer that the user creates the secret in the web app.
- Names are 2-64 characters: lowercase letters, digits, `-` and `_`.
- **Where workspace secrets are referenced by id:**
  - stream source credentials (`{"secret_id": …}`)
  - provider configs
  - MCP OAuth app credentials
- **Where they are not referenced:** an MCP connection's `json_spec`. Its values are moved to the secret store automatically (`connections.md` §3).
- Never echo secret values back, and never put them in agent instructions, run descriptions or stream processor code.

## Workspace files

Shared storage that agents and people read and write, and the place for facts about the organization. An agent reads it with the `agentarea/context` toolset; the files are not added to its prompt, so its instruction should say where to start, e.g. `context/index.md`.

- `workspace_files_list(prefix?)` lists files.
- `workspace_files_read(path)` reads UTF-8 text up to 512 KB.
- `workspace_files_get_url(path)` gives a download link. It needs this connection's bearer token, so a plain web fetch fails.
- `workspace_files_upload_urls(files[{path, sha256, content_type?}])` returns presigned PUT URLs, at most 100 per call.
- `workspace_files_delete(path)` moves the file to `.trash/`, where it can be restored.
- For whole folders the CLI is better, since it hashes locally and keeps URLs out of the chat: `agentarea files sync <dir> [prefix] --workspace <slug>`.

A run's own published files are a different thing: `runs_list_artifacts(run_id)` gives short-lived download URLs for them.

## Clients (exposing AgentArea to outside harnesses)

A client is one governed endpoint (`<API>/mcp/clients/<id>`) that serves exactly what is attached to it:
- connections (`clients_add_connection`, with optional `namespace_prefix` and `allowed_tools`);
- platform toolsets (`clients_add_platform_toolset`, e.g. `agentarea/runs`, minus `disabled_methods`);
- skills (`clients_add_skill`, served through an `activate_skill` tool).

This is how a team gives Claude Code or Codex exactly the tools it should have. Attaching widens what that outside harness can do, so it is privileged: confirm with the user. Tools from attached connections appear as `<prefix>__<tool>`.

**Running an agent on a CLI subscription.** A client of kind codex or claude can also execute an agent's tasks on that CLI's subscription:
- `agents_create` / `agents_update` with `client_id`;
- the runner itself: `agentarea runner register --key …`, then `agentarea runner codex|claude`;
- `clients_update` sets that runner's `default_model`, `allow_domains` (the hosts its sandbox may reach) and `sandbox`. `sandbox=false` runs commands unconfined on the runner's machine, so confirm that one.
