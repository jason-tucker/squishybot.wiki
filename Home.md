# SquishyBot Wiki

SquishyBot is a multipurpose Discord bot for a single server. Its core feature is **dynamic auto voice channels** — join a hub and the bot converts it into your own room, with a private text channel and an interactive Components V2 control panel. Around that it bundles game roles + LFG (`/play`), self-service profiles/birthdays, staff-role requests, auto-threads, social-feed reposting, reaction roles, channel archiving, and an owner-reviewed `/report → GitHub issue` flow — almost all configurable at runtime via `/sudo → Settings`.

## Pages

| Page | Description |
|---|---|
| [Architecture](Architecture) | Boot sequence, services, reconciler, Docker + Redis bus |
| [Auto Voice Channels](Auto-Voice-Channels) | The hub → auto channel flow, control panel, owner grace, lockdown |
| [Slash Commands](Slash-Commands) | All 8 commands + the Manage context menu, and the `/sudo` settings surface |
| [Staff Roles](Staff-Roles) | The 7 staff roles, the `/settings → Staff Role` request flow, and provisioning |
| [Bot Owner](Bot-Owner) | Bot-owner authority (stricter than sudo), Team resolution, kill switches |
| [Deployment](Deployment) | CI/CD, GHCR, watchtower, the `squishybot` CLI, secrets |
| [Database Schema](Database-Schema) | All 19 tables and their purpose |
| [Environment Variables](Environment-Variables) | Full env var reference |
| [Feature Roadmap](Feature-Roadmap) | Shipped features and the active backlog |

## Quick links
- [Repo](https://github.com/jason-tucker/squishybot) · [Project board](https://github.com/users/jason-tucker/projects/3) · [CLAUDE.md](https://github.com/jason-tucker/squishybot/blob/main/CLAUDE.md)
