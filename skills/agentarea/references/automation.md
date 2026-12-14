# Automation: schedules, saved tasks, event triggers, bundles

There are three ways to make an agent run without someone asking each time. Pick by what starts the work:

| Starts the work | Use |
|---|---|
| A moment in time, once | `runs_start(..., scheduled_at="2026-09-01T09:00:00+03:00")` |
| A schedule (every weekday at 9, every hour) | a **cron trigger** (below) |
| Something happening outside: a webhook, a Telegram or Slack message, an email, a new RSS item, another agent's task failing | a **stream trigger**. Read the `agentarea-streams` skill. |

There is no webhook trigger type. A webhook is a *source* of a stream, and a stream trigger runs the agent on the stream's events.

## Saved tasks

A saved task is an agent plus what to ask it plus parameters, kept under a name:
- `task_definitions_create(name, agent_id, description, parameters?)` saves one.
- `task_definitions_run(definition_id, parameters?)` runs it now. The parameters given are merged over the saved ones for this run only.
- A trigger can point at it with `task_definition_id`, so each firing asks the saved text instead of `task_parameters.text`.

Use a saved task when the same ask is run by hand and by a schedule, or when the ask is long and you want it edited in one place.

## Cron triggers

`triggers_create_cron(name, agent_id, cron_expression, task_parameters={"text": "<what the agent should do each time>"} | task_definition_id, timezone="UTC"|"Europe/Berlin"|…, enabled=…, failure_threshold=5, conditions?)`

- **Expression.** 5 or 6 fields, read in `timezone`. Set the timezone the user thinks in; the default is UTC. Cron cannot express a year, so a "one-shot" cron fires again next year: use `scheduled_at` for a single run.
- **The ask.** `task_parameters.text` is the instruction each run receives, unless `task_definition_id` names a saved task. A schedule tick carries no event data, so there is no other source for the ask. Write it as a complete task, not a fragment.
- **`enabled` defaults to `true`.** Pass `enabled=false` to create it off.
- **Cost.** Every firing is a paid run, and triggers have no budget of their own. Make sure the agent or workspace has a sensible per-run budget (`policies_preview_effective_policy`) before enabling.
- **Recommended order:**
  1. Create it with `enabled=false`.
  2. Run the same task once by hand (`runs_start`, or `task_definitions_run`) and show the user the result.
  3. Then `triggers_enable`.
- **Self-disabling.** After `failure_threshold` consecutive failed runs (default 5, range 1-100), the trigger disables itself and stays off until re-enabled. A completed run resets the counter. `triggers_get_history` shows why it stopped.
- **Owner.** A trigger whose agent was archived is stopped. One whose creator left the workspace may be marked `needs_owner`; whoever enables it again takes it over.

## Conditions

A trigger can carry `conditions` so that only some firings start a run.

- An `llm` condition (`{"type": "llm", "description": "...", "model_id": "<model instance id>"}`) runs a model call for **every** candidate firing.
- That call happens outside any run budget. It is fine for low volume and expensive for chatty sources.
- Prefer a narrower stream `event_filter` or a `rule` condition when the check is structural.

## Bundles and the catalog

"Bundle" means two different things.

**A catalog bundle** installs a ready-made set (agents, connections, skills, automations) into the workspace.
- Install it in the web app (`https://app.agentarea.ai/bundles/import?src=<url>`) or over REST (analyze, then install). There is no MCP tool for it.
- Analyze or preview first, and tell the user what will be created.
- Installation is not transactional and has no uninstall: a partial install must be cleaned up by hand.
- Automations and channels from a bundle install **disabled**. Enable them deliberately after checking.

**A bundle folder** keeps your own workspace as files in git, deployed and redeployed with `agentarea deploy`.
- Use the `agentarea-bundle` skill for this.
- In a workspace managed by a bundle folder, change things in the folder, not with the MCP write tools. A hand edit is invisible to the folder and is overwritten or orphaned by the next deploy.

`workspace_config_export()` (admin) returns the workspace as an importable bundle YAML, which is useful for review or as a starting point.
