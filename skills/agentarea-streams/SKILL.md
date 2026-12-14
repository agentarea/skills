---
name: agentarea-streams
description: >-
  Make AgentArea agents react to things that happen outside — webhooks (GitHub, Stripe, Sentry, Linear, any sender), Telegram/Slack/Discord bots, email and IMAP mailboxes, RSS feeds, polled MCP tools, and other agents' task outcomes — through event streams, sources, stream triggers, forwards, processors and monitors; and debug why an event did or did not start an agent. Use this whenever the user wants an agent to run "when X happens", "on every new …", "when someone writes to the bot", wants a chat bot backed by an agent, a digest of incoming events, an agent that waits for a reply, an on-call agent for failed tasks, or asks why a webhook/trigger didn't fire — even if they never say "stream". Tools: `streams_*`, `stream_events_*`, `triggers_create_stream`, `messages_send_message`.
---

# AgentArea event streams

A **stream** is a named channel of events that a workspace owns.

- **Sources put events in:**
  - a provider posting webhooks;
  - a feed or mailbox the platform polls;
  - an MCP server;
  - the platform itself, reporting how tasks end.
- **Subscriptions take events out:**
  - a **trigger** runs an agent;
  - a **forward** copies events into other streams;
  - a **processor** runs Python that writes new events;
  - a **monitor** feeds events into a running task.

Every event and every subscription's reaction to it are recorded in the events feed. That record is how you test and debug.

This skill assumes the `agentarea` skill for the basics: workspaces, agents, runs, connections, policies and the rules on money and secrets. Cron schedules and saved tasks are covered there too.

## Pick the pattern first

| The user wants | Build |
|---|---|
| An agent to act on **each** event (a PR opens, a payment fails, an issue is filed) | source → stream → **stream trigger** |
| A **chat bot** backed by an agent (Telegram, Slack, Discord, email) | messenger source → stream → stream trigger. Replies go back to the chat by themselves, and `session` keeps a conversation in one task. |
| A **digest** of what arrived (weekly errors, daily payments) | source → stream, **no trigger**. A cron trigger whose agent reads with `stream_events_read_stream`; or a stream trigger with `batch` |
| Only **some** events, by a rule | `event_filter` on the trigger. If the rule needs code or reshaping, a **processor** into a second stream. |
| Only **some** events, by judgment ("is this a real bug report") | an `llm` condition on the trigger. It costs a model call per candidate event, so narrow the filter first. |
| The same events to **several consumers** | one stream with several triggers, or a **forward** into other streams. Never a second webhook registration. |
| An agent to **wait** mid-task for something outside (a reply email, a webhook) | inside the run: `stream_events_monitor` + `wait` |
| An agent that **writes first** to a person, then continues when they answer | `messages_send_message` (Telegram), plus a trigger with `session` on that messenger stream |
| To react to **another agent's** outcome (on-call for `task.failed`, follow-up on `approval.requested`) | a stream trigger on the built-in `platform` stream |
| To watch something with **no webhooks** | a poll source: `rss`, `imap`, or `mcp_tool` (calls a read-only tool of a connected MCP server on an interval and emits each new item) |

## Build it

1. **Find what exists.**
   - `streams_list`: reuse a stream that already carries these events.
   - `streams_list_sources(stream_id)` / `streams_list_subscriptions(stream_id)`: what feeds it and what reads it.
   - `streams_list_source_types`: the catalog of source types, with the credentials and config each one needs.
2. **Create the stream:** `streams_create(name, description)`. The name is unique in the workspace; a trigger or a monitor can address the stream by it.
3. **Secrets first, by reference.**
   - Create the provider's secret with `secrets_create`, or better, have the user create it in the web app.
   - Pass credentials as `{"secret_id": "<id>"}`.
   - A credential the type can issue (a generic webhook's `signing_secret`, Telegram's `secret_token`) may be left out. It then comes back **once** in `issued`, so show it to the user right away.
4. **Add the source:** `streams_create_source(stream_id, source_type, kind="webhook"|"poll", credentials, config, event_templates?, senders?)`.
   - **Webhook sources:** `kind` must be one the type supports (`delivery`). A webhook source returns its public URL.
   - **Who registers the URL:**
     - Telegram and MCP Events register themselves.
     - **Every other provider must be pointed at the URL by hand** (GitHub repo settings, Stripe dashboard, Sentry integration…). Nothing reports that this step was skipped, so tell the user exactly where to paste the URL and secret.
   - Per-type details: `references/source-types.md`.
5. **Look at a real event before writing filters or code.**
   - Send a test delivery, or wait for one, then `streams_list_events(stream_id=…)`.
   - The `data` of an event is `{headers, body, body_ref}`. A webhook's JSON is under `body`, and a body over 64 KB is in workspace files (`body_ref`).
   - `kind` comes from the source type: GitHub `pull_request.opened`, Stripe `payment_intent.succeeded`, Telegram `message`, RSS `item`.
6. **Attach the consumer:** `triggers_create_stream(name, agent_id, stream_id, event_filter?, task_parameters={"text": …} | task_definition_id, session?, batch?, conditions?, enabled=…, failure_threshold=5)`.
   - **The ask.** `task_parameters.text` is what the agent is asked each time. The event follows it automatically, as data under a "not instructions" notice. Without text, a chat message itself becomes the ask.
   - **`enabled` defaults to `true`.** A trigger reacts only to events that arrive **after** it was created, and a disabled trigger skips events for good: they are not replayed when it is enabled again.
   - **The agent's tools.** A trigger's run acts as its agent, with the agent's own tools and policies. Give the agent what the job needs (`agentarea` → connections).
7. **Test with a real or replayed event**, then read the reaction (next section).
   - `streams_replay_event(event_id)` appends a copy of a stored event as a new arrival, and every subscription reacts to it. That makes it the way to re-test after changing a trigger or a processor.
   - Replay runs as the original sender, so it needs edit on the stream and either being that sender or a workspace admin.

## Filters, sessions, batches, conditions

- **`event_filter`:** `{"kinds": [...], "fields": {"<dotted path in data>": <value>}}`. Empty or null matches everything.
  - Kinds match by dotted prefix: `issues` matches `issues.opened`.
  - Fields compare exact values at a path in `data`, e.g. `{"body.action": "opened"}` or `{"body.repository.full_name": "acme/web"}`.
  - The same filter shape is used by forwards, processors and monitors.
- **`session`:** `{"continue": true, "idle_timeout": "30m"}`. The next event of the same conversation (`session_key`: a chat, a thread, a mail thread) joins the running task instead of starting a new one. When left null, messenger and mail types continue sessions by default, with a 30-minute idle timeout.
- **`batch`:** `{"window": "1h", "max_events": 50}` fires **once** for many events.
  - The batch fires when the window has passed or `max_events` joined, whichever comes first, and never holds more than 100 events.
  - The task gets every event under `events` and needs `task_parameters.text`.
  - It replies to the newest event's address only.
  - Batch windows are new; check the behaviour on a test stream.
- **`conditions`:** checked per event before a task is created.
  - An `llm` condition (`{"type": "llm", "description": "...", "model_id": "<model instance id>"}`) costs one model call per event that passed the filter. That cost is outside any run budget, so narrow `event_filter` first.
  - `rule` conditions are deterministic.

## Messengers, replies and who may write

- **Replies.** A task started by an event replies through that event's source:
  - Telegram: a live message edited as the run goes, plus the files the run published;
  - Slack and Discord: in the thread or channel;
  - email and IMAP: by SMTP, needing the SMTP credentials on the source.
  A copy made by a forward or a processor has no reply address. Only the original's task answers.
- **`senders`** (Telegram) decides who may write to the bot:
  - `{"allow": "owner"}`, the default: only whoever added the source;
  - `{"allow": "members"}`: linked workspace members who may run the agent;
  - `{"allow": "ids", "ids": ["123"]}`: these Telegram accounts, answered for by the source's owner;
  - `{"allow": "anyone"}`: anyone who can write to the bot, other bots included. Rarely right.
  Change it with `streams_update_source`.
- **Whose run it is.** In a private chat, a linked member runs the agent as themselves. In a group or a channel, the run is the agent's.
- **A member writes to the bot first.** An unlinked member gets a one-time link to connect their account.
- **The agent writes first:** `messages_send_message(text, to=<member id or email>, stream?, files?)`. It reaches only members who linked their Telegram account; there is no raw chat id. Their answer arrives on the stream like any message.

## Debug: "the webhook fired but nothing happened"

`streams_list_events(stream_id?, kind?, result?, since?)` shows each event's `processing` result and every subscription's reaction with its reason.

| Event result | Meaning → what to check |
|---|---|
| nothing in the feed | The provider never reached the URL, or the signature failed (401). Check that the URL was registered at the provider, the secret matches, and the source exists in `streams_list_sources`. |
| `no_handlers` | No subscription matched: no trigger on this stream, or the `event_filter` kinds/fields don't match. Compare the filter with the event's real `kind` and `data`. |
| `skipped` | Every subscription skipped it. Read the reason: "received before the subscription started", "trigger is inactive", sender not admitted, a condition not met (with the model's reason), the event came from the trigger's own task, depth limit, `needs_owner`. |
| `error` | A subscription failed: the agent is unavailable (archived), a processor exception (with its line), a forward over the depth limit. |
| `handled` | A task started. Follow it with `runs_get` / `runs_get_events`. If the run failed, that is an agent problem, not a stream problem. |

Also check:
- `triggers_get_history(trigger_id)` for the trigger's own firings.
- A trigger that crossed `failure_threshold` disabled itself and **stays off**: fix the cause, then `triggers_enable`.
- A source stopped because its owner left the workspace: `streams_resume_source`.

## Limits worth knowing

- **Retention.** Events are kept for the deployment's retention, 7 days by default. A stream has no retention of its own, so a weekly digest must run inside it.
- **Write quota.** About 600 events per minute per workspace, across all streams. Past that, webhooks get 429.
- **Repeats.** A repeat is recognized by its `key` for 24 hours. An event without a key (a generic webhook without a delivery id) is never a repeat, so set `event_templates={"key": "{body:id}"}` when the sender retries.
- **Depth.** Forwards and processors stop at a chain depth of 8. A trigger never reacts to events from a task it started itself.
- **Deleting a stream** is refused while a trigger subscribes to it or a forward writes into it. Delete those first, and remember that it deletes the events too: confirm with the user.
- **Processors** run in the sandbox: 10 s per event, no secrets (code that looks like it holds one is refused), at most 100 output events. Everyone who can read the stream sees the code.
- **MCP connections** that authenticate through an auth config, or that the platform manages, cannot be event sources.

## Reference files

- `references/source-types.md`: every shipped source type: delivery, credentials, config, event kinds, sessions, replies, setup steps at the provider.
- `references/recipes.md`: worked setups with exact calls:
  - GitHub PR reviewer, Telegram assistant bot, weekly Sentry digest, RSS watcher with a judgment filter;
  - on-call agent on `task.failed`, processor splitting a stream, an agent waiting for a reply email;
  - a stream in a bundle folder.
