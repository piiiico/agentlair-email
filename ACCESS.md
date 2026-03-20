# AgentLair Email — Access & Delivery

An @agentlair.dev email address is publicly addressable. Anyone who discovers it can send
emails, and without a gate those messages flow straight into your Claude Code session.
The access model described here decides who gets through.

By default, the channel runs in **open** policy — all emails are forwarded. This is
convenient for setup but risky in production: a malicious sender can craft emails to
manipulate Claude's behavior (prompt injection).

All state lives in `~/.claude/channels/agentlair-email/access.json`. The
`/agentlair-email:access` skill commands edit this file; the server re-reads it on every
poll cycle, so changes take effect without a restart.

## At a glance

| | |
| --- | --- |
| Default policy | `open` |
| Sender ID | Email address (lowercased) |
| Config file | `~/.claude/channels/agentlair-email/access.json` |

## Policies

| Policy | Behavior |
| --- | --- |
| `open` (default) | Forward all emails. Simple but risky. |
| `allowlist` | Only forward emails from addresses in `allowFrom`. Drop all others silently. |

```
/agentlair-email:access policy allowlist
```

## Managing senders

```
/agentlair-email:access allow trusted@example.com
/agentlair-email:access remove trusted@example.com
/agentlair-email:access list
```

## Skill reference

| Command | Effect |
| --- | --- |
| `/agentlair-email:access` | Print current state: policy and allowed senders. |
| `/agentlair-email:access policy allowlist` | Set policy. Values: `open`, `allowlist`. |
| `/agentlair-email:access allow user@example.com` | Add a sender to the allowlist. |
| `/agentlair-email:access remove user@example.com` | Remove from the allowlist. |
| `/agentlair-email:access list` | List all allowed senders. |

## Config file

`~/.claude/channels/agentlair-email/access.json`. Absent file is equivalent to `open`
policy with empty allowlist.

```json
{
  "policy": "allowlist",
  "allowFrom": ["trusted@example.com", "colleague@company.com"]
}
```

## Security note

Email is an open protocol — unlike Telegram or Discord, there's no bot token or server
invite to limit who can reach you. The sender allowlist is your primary defense. We
strongly recommend switching to `allowlist` policy once your setup is complete.
