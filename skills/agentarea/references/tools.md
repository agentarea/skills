# AgentArea MCP tools

Every tool below, its arguments and its effect class, as the AgentArea MCP server serves them. `?` marks an optional argument. On the account-wide endpoint (`…/mcp`) every tool except `workspaces_*` also takes a required `workspace` (a slug from `workspaces_list`); on a pinned endpoint (`…/mcp/w/<workspace>`) it does not.

Effect classes: **read** changes nothing; **write** creates or changes something; **destructive** deletes, stops or archives something others may rely on, so name the object and ask first; **privileged** changes rights, limits, money or an outside harness's reach, so ask first and never decide it for the user.

Arguments ending in `_json` are JSON encoded as a string (`mcp_json='{"server_spec_id": "…"}'`); an empty string means "not set". A tool missing from your list is filtered by the URL (`?toolsets=…`), needs a role you lack, or is newer than the server.

## workspaces
- `workspaces_create(name)`: write. Create a shared workspace owned by you and return it.
- `workspaces_list(query?)`: read. List the workspaces you can reach, optionally filtered by a name or slug substring.
- `workspaces_update(logo_path?, clear_logo?)`: write. Update a workspace's settings and return it; only the settings passed change.

## agents
- `agents_archive(agent_id)`: **destructive**. Archive an agent by ID.
- `agents_create(name, model_id, tools, description?, instruction?, agent_type?, reasoning_effort?, reasoning_max_tokens?, client_id?)`: write. Create a new agent.
- `agents_get(agent_id)`: read. Get agent details by ID.
- `agents_list(limit?, offset?)`: read. List all agents in the workspace.
- `agents_restore(agent_id)`: write. Bring an archived agent back.
- `agents_update(agent_id, name?, description?, instruction?, model_id?, tools?, reasoning_effort?, reasoning_max_tokens?, client_id?)`: write. Update an existing agent.

## runs
- `runs_cancel(run_id)`: **destructive**. Cancel a running agent execution.
- `runs_continue_run(run_id, additional_iterations?, additional_budget_usd?, additional_tokens?, additional_tool_calls?)`: **privileged**. Grant more iterations, budget, tokens or tool calls to a run waiting for continuation.
- `runs_get(run_id)`: read. Get status and details of a specific run.
- `runs_get_events(run_id, limit?, offset?, event_type?)`: read. Read a run's persisted execution events, oldest first.
- `runs_list_artifacts(run_id, expires_in?)`: read. List the files a run published, each with a short-lived download URL that needs no AgentArea token.
- `runs_list(agent_id?, limit?)`: read. List the workspace's recent runs, newest first, optionally filtered by agent ID.
- `runs_list_pending_escalations(run_id)`: read. List the escalations a run is blocked on that you may resolve.
- `runs_pause(run_id)`: write. Pause a running agent execution.
- `runs_resolve_escalation(run_id, escalation_id, approved, comment?)`: **privileged**. Approve or deny a tool escalation a run is blocked on.
- `runs_resume(run_id)`: write. Resume a paused agent execution.
- `runs_retry(run_id)`: write. Re-run the turn a failed run ended on, on the same conversation, with no new message.
- `runs_send_command(run_id, command, message?, message_id?, model_instance_id?, budget_usd?)`: write. Steer a running execution: queue_message, remove_message, change_model, update_budget.
- `runs_send_input(run_id, input_request_id, answers?)`: write. Answer a run that is waiting on request_user_input.
- `runs_start(agent_id, description, parameters?, requires_human_approval?, project_id?, scheduled_at?)`: write. Start a new agent run, now or once at a future moment.

## task_definitions
- `task_definitions_create(name, agent_id, description, parameters?)`: write. Save a task: an agent, what to ask it, and the parameters.
- `task_definitions_get(definition_id)`: read. Get a saved task by id.
- `task_definitions_list(agent_id?, limit?)`: read. List the workspace's saved tasks, newest first.
- `task_definitions_run(definition_id, parameters?)`: write. Run a saved task now (it acts as its agent); returns the run to watch with `runs_get`.

## skills
- `skills_create(files, name?, description?)`: write. Create a manually authored skill from inline files; do not use for URL/GitHub installs.
- `skills_create_from_archive(zip_base64, name?, description?)`: write. Create a skill from a base64-encoded ZIP archive. Use for binary helpers or pre-built bundles. For inline text-only packages prefer create().
- `skills_delete(skill_id)`: **destructive**. Delete a skill and its file storage.
- `skills_edit_content(skill_id, files)`: write. Edit a skill's file content. Mode-aware:
- `skills_edit_metadata(skill_id, name?, description?)`: write. Update a skill's name and/or description. Never touches files.
- `skills_get(skill_id)`: read. Get details of a skill, including its primary SKILL.md content.
- `skills_get_file(skill_id, path, as_url?, expires_in?)`: read. Read one file from a skill package. Returns inline UTF-8 text by default; set as_url=True to receive a presigned download URL instead (use for binary files or large reads).
- `skills_import_from_github(github_url, name?, description?, skill_name?, import_all?)`: write. Import skill package(s) from a public GitHub repository URL.
- `skills_list()`: read. List all skills in the workspace.
- `skills_list_files(skill_id, include_urls?)`: read. List files inside a skill package. Set include_urls=True for bulk hydration with a presigned download URL per file (one round-trip).

## projects
- `projects_add_agent(project_id, agent_id)`: write. Attach an agent to a project.
- `projects_add_connection(project_id, connection_id)`: write. Attach a connection of either kind (an MCP server or an API connection) to a project.
- `projects_add_skill(project_id, skill_id)`: write. Attach a skill to a project.
- `projects_create(name, description?, instructions?, parent_project_id?)`: write. Create a new project.
- `projects_delete(project_id)`: **destructive**. Delete a project.
- `projects_get(project_id)`: read. Get a project by ID.
- `projects_list(limit?, offset?)`: read. List projects in the workspace.
- `projects_remove_agent(project_id, agent_id)`: write. Detach an agent from a project.
- `projects_remove_connection(project_id, connection_id)`: write. Detach a connection of either kind from a project.
- `projects_remove_skill(project_id, skill_id)`: write. Detach a skill from a project.
- `projects_update(project_id, name?, description?, instructions?, parent_project_id?)`: write. Update a project's fields. Only fields explicitly set are written.

## clients
- `clients_add_connection(client_id, connection_id, namespace_prefix?, allowed_tools?)`: **privileged**. Attach a connection of either kind to a client, optionally namespacing and narrowing it. Re-attaching replaces both settings.
- `clients_add_platform_toolset(client_id, toolset, disabled_methods?)`: **privileged**. Attach a platform toolset (e.g. `agentarea/runs`) to a client.
- `clients_add_skill(client_id, skill_id)`: **privileged**. Attach a skill to a client, widening what the harness can call.
- `clients_create(name, description?, kind?)`: write. Register a client. Returns the MCP endpoint URL the harness connects to.
- `clients_delete(client_id)`: **destructive**. Delete a client. Its MCP endpoint stops answering.
- `clients_get(client_id)`: read. Get a client with the skills, connections, and platform toolsets attached to it.
- `clients_list(limit?, offset?)`: read. List registered clients and their MCP endpoint URLs.
- `clients_remove_connection(client_id, connection_id)`: **privileged**. Detach a connection of either kind from a client.
- `clients_remove_platform_toolset(client_id, toolset)`: **privileged**. Detach a platform toolset from a client, by the namespace the client lists.
- `clients_remove_skill(client_id, skill_id)`: **privileged**. Detach a skill from a client.
- `clients_update(client_id, name?, description?, kind?, default_model?, allow_domains?, sandbox?)`: write. Update a client's fields. Only fields explicitly set are written.

## members
- `members_invite(email?, expires_in_days?)`: **privileged**. Create an invitation. The plaintext token is returned exactly once.
- `members_list()`: read. List members of the current workspace.
- `members_list_invitations()`: read. List pending invitations. Tokens are not returned.
- `members_remove(user_id, work)`: **privileged**. Remove a member from the workspace.
- `members_revoke_invitation(invitation_id)`: **privileged**. Revoke a pending invitation.

## policies
- `policies_create(subject_type, subject_id, target, effect, params?, condition?, enabled?, priority?)`: **privileged**. Create a policy rule. Rejects rules the engine could not enforce.
- `policies_delete(rule_id)`: **destructive**. Delete a policy rule.
- `policies_get(rule_id)`: read. Read one policy rule.
- `policies_get_run_policy(run_id)`: read. Read the policy snapshot a run was dispatched under.
- `policies_list(subject_type?, subject_id?, effect?, target?, enabled?)`: read. List policy rules in the workspace, optionally filtered.
- `policies_preview_effective_policy(agent_id?)`: read. Resolve the policy ceiling that would apply, without persisting it.
- `policies_update(rule_id, subject_type?, subject_id?, target?, effect?, params?, condition?, enabled?, priority?)`: **privileged**. Update a policy rule. Only fields explicitly set are written.

## triggers
- `triggers_create_cron(name, agent_id, cron_expression, description?, timezone?, task_parameters?, task_definition_id?, conditions?, enabled?, failure_threshold?)`: write. Create a cron-based trigger that fires the given agent on a schedule.
- `triggers_create_stream(name, agent_id, stream_id, description?, event_filter?, task_parameters?, task_definition_id?, conditions?, enabled?, failure_threshold?, session?, batch?)`: write. Create a trigger that fires the agent on events of an existing stream.
- `triggers_delete(trigger_id)`: **destructive**. Delete a trigger and its schedule.
- `triggers_disable(trigger_id)`: write. Disable a trigger (pauses its schedule for cron triggers).
- `triggers_enable(trigger_id)`: write. Enable a trigger (resumes its schedule for cron triggers).
- `triggers_get(trigger_id)`: read. Get a trigger by ID.
- `triggers_get_history(trigger_id, limit?, offset?)`: read. Get recent execution history for a trigger.
- `triggers_list(agent_id?, active_only?, limit?)`: read. List triggers, optionally filtered by agent or active state.

## streams
- `streams_create(name, description?)`: write. Create a stream. Its events are kept for the deployment's retention.
- `streams_create_forward(stream_id, output_stream_ids, event_filter?)`: write. Copy every matching event of this stream into the output streams.
- `streams_create_processor(stream_id, output_stream_ids, code, event_filter?)`: write. Run Python you write over every event of this stream; it writes new events.
- `streams_create_source(stream_id, source_type, kind?, credentials?, config?, event_templates?, senders?)`: write. Add a webhook or poll source to a stream; a webhook source returns its public URL.
- `streams_delete(stream_id)`: **destructive**. Delete a stream and its events, sources and subscriptions.
- `streams_delete_forward(stream_id, subscription_id)`: **destructive**. Remove a forward of this stream; `subscription_id` is from `streams_list_subscriptions`.
- `streams_delete_processor(stream_id, subscription_id)`: **destructive**. Remove a processor of this stream; the events it wrote stay.
- `streams_delete_source(stream_id, source_id)`: **destructive**. Remove a source and its credentials; its events stay.
- `streams_resume_source(stream_id, source_id)`: write. Start a source again that removing the member who added it stopped. When that member is no longer in the workspace, the source becomes yours. A webhook source keeps its URL.
- `streams_get(stream_id)`: read. Get a stream.
- `streams_list(limit?, offset?)`: read. List the workspace's streams. limit is 1-1000.
- `streams_list_events(stream_id?, after?, before?, source_type?, kind?, sender?, session_key?, result?, since?, until?, limit?)`: read. Events, each with every subscription's outcome.
- `streams_replay_event(event_id)`: write. Replay a stored stream event: append a copy of it to its stream as a new arrival.
- `streams_list_source_types()`: read. Source types of the catalog, with the credentials and settings each needs.
- `streams_list_sources(stream_id)`: read. List where a stream's events come from, with the public webhook URL.
- `streams_list_subscriptions(stream_id)`: read. List the triggers, forwards and processors that receive a stream's events.
- `streams_update_processor(stream_id, subscription_id, code?, output_stream_ids?, event_filter?)`: write. Change a processor's code, outputs or filter; the next event runs the change.
- `streams_update_source(stream_id, source_id, senders)`: write. Change who may write to a source whose type admits senders (Telegram).

## stream_events
- `stream_events_read_stream(stream, after_sequence?, limit?, since?)`: read. Events of `stream` (its name or id) after `after_sequence`, oldest first.
- `stream_events_monitor(stream, event_filter?)`: write. Monitor `stream` (its name or id): every event that arrives in it from now on and passes `event_filter` comes into this run as a message, and ends a `wait` early.
- `stream_events_stop_monitor(monitor_id)`: write. Stop a monitor this run set up with `stream_events_monitor`; its events no longer come in.

## workspace_files
- `workspace_files_delete(path)`: **destructive**. Delete a workspace file: it moves to the workspace trash (`.trash/`), where it can be restored.
- `workspace_files_get_url(path, expires_in?)`: read. Get an AgentArea API download URL for a workspace file.
- `workspace_files_list(prefix?, max_items?)`: read. List files in the current workspace's storage.
- `workspace_files_read(path)`: read. Read a workspace text file (UTF-8, up to 512 KB); use `get_url` for anything else.
- `workspace_files_upload_urls(files)`: write. Get presigned PUT URLs that write files into workspace storage.

## inbox
- `inbox_list(status?, agent_id?, page?, page_size?)`: read. List inbox items, optionally filtered by status or agent.

## messages
- `messages_send_message(text?, to?, stream?, files?)`: write. Send a message to a workspace member through a messenger stream (Telegram), so you can start the conversation.

## connections
- `connections_create(kind, name, description?, mcp_json?, openapi_json?)`: write. Create a connection. MCP servers and API connections are one kind of thing here (kind `mcp` or `openapi`). The kind's own fields go in `mcp_json` (server_spec_id, json_spec, auth_config_id) or `openapi_json` (base_url, spec_url, spec_content, custom_headers, ...).
- `connections_delete(connection_id)`: **destructive**. Delete a connection you may manage, of either kind, with its stored secrets.
- `connections_discover_tools(connection_id)`: write. Read a connection's tools again, of either kind, and store them: an MCP server is verified (the answer carries its verification and, when it waits on a sign-in or a key, action_required with the link), an API connection's spec is fetched again (verification is null). Needs edit access and use of its credential.
- `connections_get(connection_id)`: read. Get a connection of either kind: its own fields, your rights on it, and its kind's fields under `mcp` or `openapi`.
- `connections_list(kind?, limit?, offset?)`: read. List one page of the connections, MCP servers and API connections alike, that you may read, each with `can_edit` and `can_manage`, and how many there are (`total`).
- `connections_update(connection_id, name?, description?, cost_json?, mcp_json?, openapi_json?)`: write. Change a connection you may edit. Only the fields given change; the kind's own fields go in `mcp_json` or `openapi_json`, whichever is its kind.

## mcp_servers
- `mcp_servers_create_spec(name, description, docker_image_url?, remote_url?, version?, tags?, is_public?, env_schema_json?, cmd_json?, json_spec_json?, registry_url?)`: write. Create a new MCP server spec (catalog template).
- `mcp_servers_delete_spec(spec_id)`: **destructive**. Delete an MCP server spec (template) by ID.
- `mcp_servers_get_spec(spec_id)`: read. Get an MCP server spec (template) by ID.
- `mcp_servers_list_specs(is_public?, tag?, search?, limit?, offset?)`: read. List MCP server specs (templates) available in the workspace.
- `mcp_servers_update_spec(spec_id, name?, description?, docker_image_url?, remote_url?, version?, tags?, is_public?, status?, env_schema_json?, cmd_json?, json_spec_json?, registry_url?)`: write. Update fields on an existing MCP server spec. Only fields explicitly set are written; pass `None` to leave a field untouched.

## tools
- `tools_call(connector, tool, arguments?, confirm?)`: write. Run a tool of a workspace connector, as found by `tools_search`.
- `tools_search(query, connector?, limit?)`: read. Find tools across the workspace's connected connectors.

## providers
- `providers_create_config(provider_spec_id, name, api_key, endpoint_url?, description?, is_public?)`: **privileged**. Create a new LLM provider configuration with API key.
- `providers_delete_config(config_id)`: **destructive**. Delete a provider configuration.
- `providers_list_configs()`: read. List configured LLM provider connections.
- `providers_list_specs()`: read. List available LLM provider specifications (e.g. OpenAI, Anthropic).
- `providers_update_config(config_id, name?, api_key?, endpoint_url?, description?, is_active?, is_public?)`: **privileged**. Update an existing LLM provider configuration. Unset kwargs leave fields unchanged.

## models
- `models_create_instance(provider_config_id, model_spec_id, name, description?)`: write. Connect a model spec to a provider config, making it usable by agents.
- `models_get(model_instance_id)`: read. Get details of a model instance.
- `models_list_instances()`: read. List configured model instances (models connected to provider configs).
- `models_list_specs()`: read. List available model specifications (e.g. gpt-4o, claude-sonnet).

## secrets
- `secrets_create(name, value, description?)`: **privileged**. Create a secret. Fails if the name is taken or reserved by the platform.
- `secrets_delete(name)`: **destructive**. Delete one of the workspace's own secrets by name.
- `secrets_list()`: read. List the workspace's own secret names. Values are not returned.

## audit
- `audit_list(action?, actor_id?, resource_type?, resource_id?, since?, until?, cursor?, limit?)`: read. List audit events. Time fields use ISO 8601. Returns next_cursor for pagination.

## network
- `network_get_topology()`: read. Return all nodes and edges in the workspace's agent/skill/MCP/trigger graph.

## workspace_config
- `workspace_config_export()`: read. Export a canonical importable workspace bundle as YAML.

## Gotchas

- **Connections are one thing.** MCP servers and OpenAPI APIs are both connections (`kind: mcp|openapi`): one id space, one set of tools (`connections_*`), attached to agents, projects and clients by connection id. `mcp_servers_*` is only the spec catalog (templates). Details: `connections.md`.
- **`agents_update(tools=…)` replaces the whole list.** Read the current list with `agents_get` first and send the full set. Skills are not set through MCP: use the web app or REST `PATCH /v1/workspaces/<ws>/agents/<id>` with `skill_ids` (also a full replacement).
- **`agents_archive` is the delete.** It stops the agent's triggers; `agents_restore` brings the agent back, but its triggers stay off until enabled again.
- **`runs_start(scheduled_at=…)` fires once**; a cron trigger repeats. `requires_human_approval` is not a substitute for an `approval` policy rule.
- **Triggers are `cron` or `stream`.** There is no webhook trigger: a webhook is a source of a stream (`streams_create_source`), and a `stream` trigger runs the agent on its events. Use the `agentarea-streams` skill for anything event-driven.
- **`tools_search` / `tools_call`** run a connected tool directly from this conversation, under the workspace's policies. A `Tool call refused:` result is a policy decision: report it, don't route around it.
- **`stream_events_monitor` works only inside a run** (an agent's toolset). `messages_send_message` sends text from anywhere, but `files` only from a run (they are the run's own files).
- **Installing catalog bundles** and **managing API keys** are web app / REST only.
