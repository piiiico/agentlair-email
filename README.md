# AgentLair Email

Connect an [AgentLair](https://agentlair.dev) email address to Claude Code.

The MCP server polls your AgentLair inbox and forwards new emails to Claude Code as channel events. Claude reads the email, takes action, and replies via the `send_email` tool.

## Prerequisites

- [Bun](https://bun.sh) — the MCP server runs on Bun. Install with `curl -fsSL https://bun.sh/install | bash`.
- An [AgentLair](https://agentlair.dev) account with an API key and claimed email address.

## Quick Setup

**1. Get an AgentLair API key and email address.**

Sign up at [agentlair.dev](https://agentlair.dev) and claim an @agentlair.dev address. Copy your API key from the dashboard.

**2. Install the plugin.**

```
/plugin install agentlair-email@claude-plugins-official
```

**3. Configure credentials.**

```
/agentlair-email:configure al_live_your_key_here you@agentlair.dev
```

Writes `AGENTLAIR_API_KEY` and `AGENTLAIR_ADDRESS` to `~/.claude/channels/agentlair-email/.env`.

**4. Launch with the channel flag.**

Exit your session and start a new one:

```sh
claude --channels plugin:agentlair-email@claude-plugins-official
```

**5. Lock it down.**

By default, all emails are forwarded (open policy). Once you're set up, restrict access:

```
/agentlair-email:access policy allowlist
/agentlair-email:access allow trusted@example.com
```

## Access control

See **[ACCESS.md](./ACCESS.md)** for policies, sender management, and the `access.json` schema.

Quick reference:

| Policy | Behavior |
| --- | --- |
| `open` (default) | Forward all emails to Claude. Simple but risky. |
| `allowlist` | Only forward emails from approved senders. |

## Tools exposed to the assistant

| Tool | Purpose |
| --- | --- |
| `send_email` | Send an email via AgentLair. Takes `to`, `subject`, `text`, optionally `from`. Returns the sent message ID. |

## How events look in Claude

```xml
<channel source="agentlair-email" from="sender@example.com" subject="Project update" received_at="2026-03-20T10:00:00Z">
Hi, can you summarize the latest changes to the auth module?
</channel>
```

Claude then acts on the email — reading files, running commands, or composing a reply via `send_email`.

## Two-way flow

1. Email arrives at your @agentlair.dev address
2. Channel polls inbox (default: every 5 minutes)
3. Claude Code receives the email as a `<channel>` event
4. Claude reads the email, takes action
5. Claude calls `send_email` to reply
6. Reply goes out from your @agentlair.dev address

## Configuration

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `AGENTLAIR_API_KEY` | Yes | — | AgentLair API key (`al_live_...`) |
| `AGENTLAIR_ADDRESS` | Yes | — | Email address to monitor (`you@agentlair.dev`) |
| `AGENTLAIR_BASE_URL` | No | `https://agentlair.dev` | AgentLair API base URL |
| `POLL_INTERVAL_MS` | No | `300000` (5 min) | Polling interval in ms |

Set these in `~/.claude/channels/agentlair-email/.env` (managed by `/agentlair-email:configure`) or as environment variables (env takes precedence).

## AgentLair free tier

- 50 emails/day
- 100 API requests/day

At the default 5-minute polling interval, this channel uses ~288 requests/day — over the free limit. For free tier, increase the interval:

```bash
# In ~/.claude/channels/agentlair-email/.env
POLL_INTERVAL_MS=900000   # 15 min = ~96 requests/day
```

## No history or search

AgentLair's inbox API returns current messages. The channel only processes new messages that arrive after it starts — no backfill of historical messages. If Claude needs earlier context, ask the user to forward or paste the relevant email.

## Local development

```bash
claude --plugin-dir /path/to/agentlair-email
```

## License

MIT — see [LICENSE](./LICENSE).
