# Connections: MCP servers and APIs

Read this whenever the user asks to connect, add, set up or fix an integration: GitHub, Slack, Linear, Notion, Jira, a database, an internal HTTP API, "an MCP from this repo", ….

A **connection** is one configured, credentialed integration in the workspace, of one of two kinds:

- `kind: mcp` is an MCP server. It is deployed from a **spec** (`mcp_servers_*_spec`, the template that says how to reach or run it).
- `kind: openapi` is an HTTP API described by an OpenAPI 3.x spec. Each operation becomes a tool.

Both kinds share one id space and one set of tools (`connections_list/get/create/update/delete/discover_tools`). They are attached to agents, projects and clients by connection id, and policies target them as `tool:conn:<connection>:<tool>`.

## The decision, in order

1. **Already there?** `connections_list(kind?)`. Look at each item's name and, for MCP, `mcp.verification.status`.
   - A connection for this service that has `succeeded` → reuse it and attach it (§6).
   - A failed one → fix it (§5) rather than creating a duplicate.
   - `can_edit` / `can_manage` say whether you may change or delete it.
2. **In the catalog?** `mcp_servers_list_specs(search="<service>")`.
   - Leave `is_public` at its default: `is_public=true` *hides* the built-in catalog.
   - The catalog has ready remote servers (GitHub, Notion, Slack, Linear, Atlassian, Sentry, Stripe, Vercel, …).
   - `mcp_servers_get_spec(id)` shows the values (`env_schema`) it needs.
   - Prefer a catalog spec: its URL and transport are already right.
3. **An HTTP API with an OpenAPI spec and no MCP server?** Make an `openapi` connection (§2e).
4. **Otherwise build an MCP spec.** Pick the recipe by how the server is delivered:
   - a hosted URL (`https://…/mcp` or `…/sse`) → remote (§2a/§2b)
   - an npm or PyPI package run with `npx` / `uvx` → command (§2c)
   - a container image that serves HTTP → docker (§2d)
5. **Create the connection** with its credentials, **discover its tools**, **check that it succeeded**, then **attach** it.

Ask the user only for what you can't find: which service or account, and credentials (or that they will complete OAuth in the browser).

## 1. Shapes you must get right

- Arguments ending in `_json` are **JSON encoded as a string**. Empty string = not set.
- `connections_create(kind="mcp", name, description?, mcp_json)`. `mcp_json` holds the MCP fields:
  - `server_spec_id` (required)
  - `json_spec`: the configuration
  - `auth_config_id`
- `connections_create(kind="openapi", name, description?, openapi_json)`. `openapi_json` holds the API fields:
  - `base_url` (required)
  - `spec_url` or `spec_content`
  - `custom_headers`, `custom_query_params`, `url_variables`, `auth_config_id`
- `connections_update(connection_id, name?, description?, cost_json?, mcp_json? | openapi_json?)` changes only the fields given. A connection's kind cannot change.
- A **spec** (`mcp_servers_create_spec`) decides the transport, once:
  - `json_spec.type` if given,
  - else `remote_url` → url,
  - else `cmd_json` → command,
  - else `docker_image_url` → docker.
  - Don't set `cmd_json` together with `docker_image_url`: the server becomes a command server and ignores the image.
- In an MCP connection's `json_spec`, only these keys matter. Transport keys (`type`, `endpoint_url`, `image`, `command`, `args`) are stripped on create and refused on update.
  - `environment`: env vars for command or docker servers
  - `headers`: HTTP headers for remote servers
  - `env_vars`: names forced into the secret store
  - `port`: docker only, create-only
- `env_schema` entries are `{"name", "description", "isSecret", "isRequired", "default"}`. `default` is for non-secrets only. The schema classifies values but does not enforce them: a missing required value shows up as a failed verification.

## 2. Recipes

### 2a. Remote MCP server with OAuth (Linear, Notion, GitHub, Atlassian, …)
Prefer the catalog spec. By hand:
```
mcp_servers_create_spec(
  name="Linear", description="Linear issues",
  remote_url="https://mcp.linear.app/mcp",
  json_spec_json='{"remotes":[{"type":"streamable-http","url":"https://mcp.linear.app/mcp"}]}')
connections_create(kind="mcp", name="Linear",
  mcp_json='{"server_spec_id":"<spec id>","json_spec":{}}')
```
- Declaring `remotes[].type` (`streamable-http` or `sse`) avoids URL guessing.
- Don't add an `Authorization` header, not even an empty one. A connection with any headers won't use its OAuth token.
- **The user must do OAuth in a browser**; no tool can.
  - `connections_discover_tools(connection_id)` answers with `action_required` and the link to open. Give the user that link.
  - Some providers (GitHub, Google) need an OAuth app. The page then asks for a client ID and secret, and the app's redirect URI must be `<API>/v1/mcp-oauth/callback`.
  - When the user is done, discover again (§4).

### 2b. Remote MCP server with an API key or token header
```
mcp_servers_create_spec(
  name="Vendor Search", description="…",
  remote_url="https://mcp.vendor.com/mcp",
  env_schema_json='[{"name":"Authorization","description":"Bearer token","isSecret":true}]',
  json_spec_json='{"remotes":[{"type":"streamable-http","url":"https://mcp.vendor.com/mcp"}]}')
connections_create(kind="mcp", name="Vendor Search",
  mcp_json='{"server_spec_id":"<id>","json_spec":{"headers":{"Authorization":"Bearer <token>"}}}')
```
- The header value is sent literally, so include the `Bearer ` prefix if the server expects it. Use the header name the vendor documents: `X-API-Key` is not interchangeable with `Authorization`.
- GitHub with a personal access token: `remote_url="https://api.githubcopilot.com/mcp/"` (with the trailing slash) and `Authorization: Bearer ghp_…`.

### 2c. npx / uvx package (stdio servers)
```
mcp_servers_create_spec(
  name="GitHub (npx)", description="GitHub via npx",
  cmd_json='["npx","-y","@modelcontextprotocol/server-github"]',
  env_schema_json='[{"name":"GITHUB_PERSONAL_ACCESS_TOKEN","description":"GitHub PAT","isSecret":true,"isRequired":true}]')
connections_create(kind="mcp", name="GitHub (npx)",
  mcp_json='{"server_spec_id":"<id>","json_spec":{"environment":{"GITHUB_PERSONAL_ACCESS_TOKEN":"<token>"}}}')
```
- Python: `cmd_json='["uvx","mcp-server-fetch"]'`.
- Runs on AgentArea's base image (Node 22, uv/uvx, Python 3.12, git) behind an HTTP bridge. Don't set `docker_image_url` or `port`.
- The first start downloads the package and can take minutes; discovery waits for it.
- Packages needing other runtimes or system libraries won't start.

### 2d. Docker image (must speak HTTP)
```
mcp_servers_create_spec(
  name="Filesystem", description="…",
  docker_image_url="mcp/filesystem:latest",
  json_spec_json='{"port":8000,"args":["/data"]}',
  env_schema_json='[{"name":"ALLOWED_DIRECTORIES","isSecret":false}]')
connections_create(kind="mcp", name="Filesystem",
  mcp_json='{"server_spec_id":"<id>","json_spec":{"environment":{"ALLOWED_DIRECTORIES":"/data"}}}')
```
- The container must serve **Streamable HTTP at `:<port>/mcp`** (default port 8000).
  - A stdio-only image hangs until `list_tools_timeout`.
  - Run it as a command (§2c) instead, or build it `FROM agentarea/agentarea-mcp-base`.
- Container args go in the spec's `json_spec_json` as `"args"`, not in `cmd_json`.
- Containers run as non-root with a read-only filesystem (only `/tmp` is writable).
- They can reach only the public internet, not private or intranet addresses.

### 2e. HTTP API with an OpenAPI spec
```
connections_create(kind="openapi", name="Billing API",
  openapi_json='{"base_url":"https://api.example.com","spec_url":"https://api.example.com/openapi.json",
                 "custom_headers":[{"name":"Authorization","value":"Bearer <token>"}]}')
```
- **Spec:** give `spec_url`, or `spec_content` (the spec as a JSON object) when the spec host is unreachable from the platform. It is parsed on create, and each operation becomes a tool.
- **Credentials:**
  - Non-safe headers such as `Authorization` are stored encrypted.
  - `custom_query_params` (`[{"name":"api_key","value":"…","secret":true}]`) covers APIs that take the key in the query string.
  - `url_variables` fill `{name}` placeholders in `base_url`, e.g. `https://api.telegram.org/bot{token}`.
  - All of these are stored encrypted and never returned.
- **OAuth2:** an `auth_config_id` mints and refreshes the tokens.
- **Spec changes:** after the API's spec changes, call `connections_discover_tools` to refresh the tool list.

## 3. Credentials

- **What becomes a secret.** A value in an MCP `environment` or `headers` goes into the secret store and is never returned when either is true:
  - it is `isSecret` in `env_schema`;
  - it is not declared in `env_schema` at all.
  Non-secret declared values stay visible.
- **Values typed into tool arguments pass through the chat.** Offer the alternative: create the connection without the secret and let the user paste it on the connection's page in the web app.
- **Never send back a masked `******` value.** It is a no-op that keeps the old value; it does not set a new one.
- **Workspace secrets (`secrets_create`) are not referenced from an MCP connection's `json_spec`.** Give the value in the connection itself, or through the web app. Stream sources and provider configs do reference workspace secrets by id.

## 4. Discover tools, and actually check the result

`connections_discover_tools(connection_id)` re-reads the connection's tools and stores them.

**For an MCP server** it verifies the server:
- It provisions the server and waits for it. A cold container can take up to about 10 minutes.
- The answer carries `verification`. When the server waits on a sign-in or a key, it also carries `action_required` with the link.
- Then confirm `mcp.verification.status == "succeeded"` and that the tool list is non-empty (`connections_get`).
- **An agent silently gets no tools from an MCP connection that hasn't verified successfully.** Never attach it and move on without checking.

**For an API connection** it fetches the spec again; `verification` is null.

Show the user the discovered tool names: they need them for `allowed_tools`.

## 5. When verification fails

| `verification.error.code` | Likely cause → fix |
|---|---|
| `mcp_error` (remote: "Could not connect to the MCP server") | Wrong URL or transport, or auth rejected (a 401 is masked as a connect failure). Check the exact canonical URL (root vs `/mcp` vs `/sse`, trailing slash), declare `remotes[].type`, check the header name and value, or complete OAuth. |
| `oauth_reauth_required` | Token expired or revoked → the user reconnects through the link `connections_discover_tools` returns. |
| `container_failed` | Missing required env var, bad value, image needs root or a writable filesystem, wrong architecture. |
| `list_tools_timeout` | Not an MCP server, or a stdio image configured as docker → use a command spec. |
| "Endpoint URL is not an allowed address" | Private, loopback or intranet host: not reachable from the cloud. |
| stuck `in_progress` | Discover again. |

**To change credentials:** `connections_update(connection_id, mcp_json='{"json_spec":{"environment":{…}}}')`, or `{"headers":{…}}` for remote servers, then discover again.

**The transport, URL or command can't change on a connection.** Fix the spec with `mcp_servers_update_spec`, which works for workspace specs only (catalog specs are read-only), or create a new connection.

**Tool lists are a snapshot.** Discover again after the server changes.

## 6. Attach it

**To an agent.** A tool entry names the connection by id:
```json
{"type": "connection", "name": "<connection id>", "settings": {"allowed_tools": ["list_issues", "create_issue"]}}
```
- **Entry type.** `type: "mcp"` / `type: "openapi"` with a connection id are also accepted (that is the shape `agents_create` documents). They bind the name to a connection of that kind only.
- **`allowed_tools`:**
  - omitted or `null` = **all** tools; `[]` = **none**; otherwise a list of raw tool names.
  - Items may also be `{"tool_name": "create_issue", "requires_user_confirmation": true}`, which turns into an approval for that tool.
- **New agent:** include the entry in `agents_create(tools=[…])`.
- **Existing agent:** `agents_get` → take its `tools` → add the entry → `agents_update(agent_id, tools=<full list>)`. The list is replaced, not merged.
- **At run time** the agent sees MCP tools as `mcp__<connection name>__<tool>`.
- **Policies** target tools as `tool:conn:<connection name or id>:<tool glob>` (see `governance.md`).

**To a project.** `projects_add_connection` only groups the connection under the project. It does **not** give any agent its tools.

**To an outside harness** (Claude Code, Codex): `clients_add_connection(client_id, connection_id, namespace_prefix?, allowed_tools?)`. It is privileged (it widens what that harness can do), so confirm first.

**To this conversation.** `tools_search` / `tools_call` run a connection's tools directly, under the workspace's policies.

## 7. Report back

Tell the user:
- what you created: spec and connection names and ids;
- whether verification succeeded, and the tools found;
- what they still need to do: complete OAuth, paste a secret;
- which agents can now use it.
