# Architecture

## How it runs

```
Developer PC
  └─ git push to GitHub main

GitHub Actions (7 GB RAM runner)
  ├─ pnpm install
  ├─ tsc → dist/          ← TypeScript compiles HERE (VPS would OOM)
  ├─ node dist/bot/registerCommands.js  ← deploy slash commands
  ├─ docker build → push to ghcr.io/jason-tucker/squishybot:latest
  └─ SSH to VPS: docker compose pull && docker compose up -d

VPS
  ├─ docker compose pull   ← pulls pre-built image from GHCR
  ├─ drizzle-kit push      ← syncs schema to Postgres on startup
  └─ node dist/index.js    ← bot runs from compiled JS
```

## Key constraint

The VPS has ~900 MB free RAM. `tsc` OOMs it. **Never run `pnpm build` or `tsc` on the VPS.** The Docker image is always built on GitHub Actions.

## Services

| Service | File | What it does |
|---|---|---|
| Hub Manager | `services/voice/hubManager.ts` | Detects hub joins, renames hub in-place, creates replacement hub |
| Auto Channel | `services/voice/autoChannel.ts` | Creates/deletes voice+text channel pair, sets permission overwrites |
| Control Panel | `services/voice/controlPanel.ts` | Posts and updates the Components V2 panel in the text channel |
| Cleanup Scheduler | `services/voice/cleanupScheduler.ts` | DB-backed timers; deletes empty channels after 30s |
| Reconciler | `services/voice/reconciler.ts` | Startup repair: fixes orphaned channels, recreates missing hubs |
| Permissions | `services/voice/permissions.ts` | `isSudo`, `isOwner`, `isHost`, `syncTextChannelPermissions` |
| Presence | `services/presence.ts` | Online/Idle/DND based on activity and errors |
| Logger | `services/logger.ts` | Console + DM to BOT_OWNER_ID on errors |

## Event flow

```
User joins hub voice channel
  └─ voiceStateUpdate fires
       └─ isHubChannel? → handleHubJoin
            ├─ rename hub → "Tucker's Valorant (2/4)"  (reads rich presence)
            ├─ insert auto_channels DB row
            ├─ create replacement hub
            ├─ create text channel (deny @everyone, allow bot + owner + sudo)
            ├─ post control panel message
            └─ add member text channel overwrite

User leaves auto voice channel
  └─ voiceStateUpdate fires
       ├─ remove text channel overwrite
       ├─ if owner left + others remain → transfer ownership
       └─ if channel empty → scheduleCleanup (30s timer)

Bot restart
  └─ clientReady → runReconciler
       ├─ verify all auto_channels in DB exist in Discord
       ├─ clean up orphaned DB rows
       ├─ restore cleanup timers
       └─ recreate missing hub channels
```

## Tech stack

| Layer | Tool |
|---|---|
| Language | TypeScript (strict) |
| Runtime | `node dist/index.js` in Docker |
| Discord | discord.js v14 |
| Database | PostgreSQL + Drizzle ORM |
| Schema | drizzle-kit push (no SQL files in git) |
| Env | Zod-validated `.env` |
| CI/CD | GitHub Actions → GHCR → VPS |
