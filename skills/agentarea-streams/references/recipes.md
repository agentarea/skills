# Recipes

Each recipe lists the calls in order.

**Before any recipe:**
- Find the ids: agent ids with `agents_list`, model instance ids with `models_list_instances`, secrets with `secrets_list`.
- On the account-wide endpoint, add `workspace` to every call.
- Ask before anything that spends money or is hard to undo (see the `agentarea` skill).

## 1. Review every opened pull request (GitHub)

```
streams_create(name="github-acme-web", description="Webhooks of acme/web")
streams_create_source(stream_id=S, source_type="github", kind="webhook",
  credentials={"webhook_secret": {"secret_id": "<secret id>"}})
→ the user adds the returned URL + secret in GitHub (events: Pull requests)
→ wait for one delivery; streams_list_events(stream_id=S) to see kind and data
triggers_create_stream(name="pr-review", agent_id=A, stream_id=S,
  event_filter={"kinds": ["pull_request.opened", "pull_request.synchronize"]},
  task_parameters={"text": "Review the pull request in the event: read the diff with the GitHub tools, comment on real problems only."},
  enabled=false)
→ check the agent has the GitHub connection with the tools it needs
triggers_enable(trigger_id) → open a test PR or streams_replay_event(<a stored PR event>)
```

## 2. A Telegram assistant bot

```
streams_create(name="tg-assistant")
streams_create_source(stream_id=S, source_type="telegram", kind="webhook",
  credentials={"bot_token": {"secret_id": "<secret holding the BotFather token>"}},
  senders={"allow": "members"})
triggers_create_stream(name="tg-chat", agent_id=A, stream_id=S,
  event_filter={"kinds": ["message"]},
  session={"continue": true, "idle_timeout": "30m"})
```

- **No `task_parameters.text`.** Each message is the ask.
- **Replies.** They come back to the chat live, with the files the run publishes.
- **Who may write.** Members link their Telegram account through the link the bot sends them. For a personal bot use `{"allow": "owner"}`.
- **Agent writes first.** Give the agent the `agentarea/messages` toolset and it can start a conversation with `messages_send_message(to=<member email>, text=…)`.

## 3. Weekly digest of Sentry errors (collect, no per-event run)

```
streams_create(name="sentry-errors")
streams_create_source(stream_id=S, source_type="sentry", kind="webhook",
  credentials={"client_secret": {"secret_id": "<id>"}})
triggers_create_cron(name="weekly-errors", agent_id=A, cron_expression="0 9 * * 1",
  timezone="Europe/Berlin",
  task_parameters={"text": "Read the sentry-errors stream for the last 7 days with stream_events_read_stream(stream='sentry-errors', since=<7 days ago>) and write a digest: top issues, new ones, trend."},
  enabled=false)
```

- The agent needs the `agentarea/stream_events` toolset.
- Retention is 7 days by default, so a weekly cadence is the maximum.
- **Alternative:** a stream trigger with `batch={"window": "24h"}` fires once a day with every event of that day under `events`.

## 4. Watch an RSS feed, act only on what matters

```
streams_create(name="tenders-feed")
streams_create_source(stream_id=S, source_type="rss", kind="poll",
  config={"url": "https://example.org/tenders.rss"})
triggers_create_stream(name="relevant-tenders", agent_id=A, stream_id=S,
  conditions={"type": "llm", "model_id": "<cheap model instance>",
              "description": "The item is a tender for video surveillance systems in the EU."},
  task_parameters={"text": "Assess the tender in the event and post a short summary to #bids."})
```

- The condition costs one model call per new item. Use a cheap model, and prefer a feed URL that is already a saved search.
- For a site without RSS that a connected MCP server can search, use `source_type="mcp_tool"` with `config={"mcp_instance_id": "<connection id>", "tool": "search", "arguments": "{\"q\": \"…\"}", "items": "results", "id": "id"}`.

## 5. On-call agent for failed tasks

```
streams_list() → find the stream named "platform" (it exists once a task has ended)
triggers_create_stream(name="on-call", agent_id=ONCALL, stream_id=PLATFORM,
  event_filter={"kinds": ["task.failed"]},
  task_parameters={"text": "A task failed. Read it with runs_get / runs_get_events, find the cause, and report it to the owner."})
```

- The on-call agent needs the `agentarea/runs` toolset.
- It never wakes itself, because a trigger ignores events from tasks it started.

## 6. Split one stream with a processor

```
streams_create(name="big-orders")   # the output stream must exist first
streams_list_events(stream_id=ORDERS, limit=5)   # see where the fields really are
streams_create_processor(stream_id=ORDERS, output_stream_ids=[BIG],
  event_filter={"kinds": ["order"]},
  code='''
def process(event):
    order = event["data"]["body"]
    if order.get("amount", 0) > 100:
        return [{"stream": "big-orders", "kind": event["kind"], "data": order}]
    return None
''')
```

- `process` must return a **list** or `None`; a single dict is an error.
- There are no secrets and no imports of credentials.
- Fix the code with `streams_update_processor`; the next event runs the new code. Re-test with `streams_replay_event`.
- To copy events unchanged, use `streams_create_forward(stream_id, output_stream_ids, event_filter)` instead.

## 7. An agent that waits for a reply email

This happens inside the agent's run; its instruction tells it how:

```
stream_events_monitor(stream="sales-inbox", event_filter={"kinds": ["message_received"]})
   # narrow with "fields" only on a path you saw in a real event of that stream
→ send the email with the mail tools
wait(...)   # ends early with woken_by: stream_event when the reply arrives
→ read the event, carry on; stream_events_stop_monitor(monitor_id) when done
```

- The agent needs the `agentarea/stream_events` toolset.
- A run holds at most 10 monitors, and they end with the run.

## 8. The same thing as files (bundle folder)

A stream and its trigger can live in a bundle folder:
- `streams/*.yaml` with `sources`, `processors` and `forwards`;
- a schedule with `on: {stream: <stream>, filter: {…}, conditions: {…}}`.

The YAML shape is in the `agentarea-bundle` skill. What the fields mean is in this skill. Credentials stay references to secrets or setup values, never literal values in git.
