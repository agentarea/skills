# Source types

`streams_list_source_types` is the live catalog. Trust it over this page when they differ.

Each type declares:
- how events arrive (`webhook`, `poll`, or both);
- the `credentials` it needs: a string, or `{"secret_id": …}` of a workspace secret;
- its `config` (strings);
- where each event's kind, key, session and sender come from.

| Type | Delivery | Credentials | Config | Event kinds | Session | Reply |
|---|---|---|---|---|---|---|
| `generic_webhook` | webhook | `signing_secret` (issued if left out) | `scheme` (`hmac`, `hmac_timestamped`, `shared_token`), `header` (default `X-Webhook-Signature`), `algorithm` (`sha256`), `prefix` | `webhook` | – | – |
| `github` | webhook | `webhook_secret` | – | `push`, `pull_request.opened`, `issues.opened`, `issue_comment.created`, `release.published`, `workflow_run.completed`, … (`<X-GitHub-Event>.<action>`) | – | – |
| `slack` | webhook | `signing_secret`, `bot_token` (`xoxb-…`, to reply) | – | `message`, `app_mention`, `reaction_added`, `command`, … | channel + thread | in the thread |
| `telegram` | webhook or poll | `bot_token`, `secret_token` (issued) | – | `message`, `edited_message`, `callback_query`, `channel_post`, … | chat | live message + files |
| `discord` | webhook | `public_key`, `bot_token` | – | interactions | – | in the channel |
| `linear` | webhook | `signing_secret` | – | issue, comment, project events | – | – |
| `stripe` | webhook | `signing_secret` | – | `payment_intent.succeeded`, `invoice.paid`, … | – | – |
| `sentry` | webhook | `client_secret` | – | issue, error, alert events | – | – |
| `gmail` | webhook | – | – | `message_received`: a Pub/Sub notice that the mailbox changed, **carrying no message** | – | – |
| `teams` | webhook | – | – | Bot Framework activities | – | – |
| `email` | webhook | `signing_secret` (issued); SMTP `username`, `password`, `smtp_host`, `smtp_port`, `from_address` to reply | `header`, `algorithm`, `prefix` | `message_received` | mail thread | by SMTP |
| `imap` | poll (60 s) | `username`, `password` (app password); SMTP fields to reply | `host`, `port`, `use_ssl`, `mailbox` (`INBOX`) | `message_received` | mail thread | by SMTP |
| `rss` | poll (300 s) | – | `url` | `item` | – | – |
| `mcp_events` | webhook or poll | `signing_secret` (issued) | `mcp_instance_id`, `event`, `arguments` (JSON) | the server's own event kinds | – | – |
| `mcp_tool` | poll (300 s) | – | `mcp_instance_id`, `tool` (read-only), `arguments` (JSON), `items` (path of the list in the answer), `id` (item id field), `id_order` (`increasing` for growing integer ids) | `item` (one per item not seen before) | – | – |
| `platform` | platform | – | – | `task.completed`, `task.failed`, `task.cancelled`, `approval.requested`, `input.request` | – | – |

## Setup at the provider

Only **Telegram** and **MCP Events** register their webhook by themselves. For every other webhook type, tell the user where to paste the source's URL and secret:

- **GitHub**
  - Repo or org → Settings → Webhooks → Add webhook.
  - Payload URL = the source URL; content type `application/json`.
  - Secret = the value behind `webhook_secret`.
  - Pick the events the agent needs.
- **Stripe**
  - Developers → Webhooks → Add endpoint with the source URL.
  - Copy its signing secret (`whsec_…`) into the workspace secret behind `signing_secret`.
- **Sentry**
  - Settings → Developer Settings → Internal Integration.
  - Webhook URL = the source URL, with the alert/issue webhooks enabled.
  - `client_secret` is the integration's client secret.
- **Linear**
  - Settings → API → Webhooks, with the source URL.
  - Copy the signing secret.
- **Slack**
  - In the app's settings: Event Subscriptions → Request URL = the source URL. The URL check is answered for you.
  - Subscribe to bot events (`message.im`, `app_mention`, …).
  - Signing secret from Basic Information; bot token from OAuth & Permissions.
- **Discord**
  - Interactions Endpoint URL = the source URL.
  - Public key from the application's General Information.
- **email (inbound parse)**
  - Point the provider's inbound-parse webhook (SendGrid, Mailgun, Postmark…) at the source URL.
  - Fill the SMTP fields if the agent should reply.
- **generic_webhook**
  - Give the sender the URL and the issued `signing_secret`.
  - The default check is an HMAC-SHA256 of the raw body in `X-Webhook-Signature`. Change it with `scheme`, `header`, `algorithm` and `prefix` to match what the sender does.
  - Set `event_templates={"key": "{body:<id field>}"}` so retries are recognized as repeats.

## Type-specific notes

- **Telegram**
  - `bot_token` comes from @BotFather.
  - Admission (`senders`) applies to private chats; groups are ignored.
  - A bot downloads files up to 20 MB. A bigger file isn't attached, and the task is told so.
- **Gmail**
  - The event says only that the mailbox changed.
  - The agent needs a Gmail connection to read the message. For a mailbox the user owns, `imap` is usually simpler.
- **IMAP / email**
  - Replies go out by SMTP from `from_address`.
  - Without the SMTP fields, the task runs but does not answer.
- **mcp_tool**
  - Turns any read-only MCP tool into a feed, e.g. "list new tenders", "search issues updated since".
  - `items` points at the list inside the tool's answer, and `id` at the field that identifies an item.
  - Only items not seen before become events.
- **mcp_events / mcp_tool**
  - Need a connected MCP server (`connections_list`, kind `mcp`).
  - A server that authenticates through an auth config, or one the platform manages, is refused as a source.
- **platform**
  - Exists once per workspace. It is written only by the platform: no sources, no forwards into it, no deleting it.
  - Bodies are summaries: task and agent ids, status, result or error cut to 500 characters with secrets masked, cost.
  - A trigger on it never reacts to tasks it started itself.
