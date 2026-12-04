# Solve Animations

Web panel used by the event team of the **Solve Community**, a French Garry's Mod Naruto roleplay server, to run its in-game events ("animations").

Event hosts and game masters use it to create events, schedule them on the RP calendar and send them for approval. The panel also tracks weekly quotas, absences, post-event reports and staff pay. A Discord bot announces every event and sends reminders automatically.

**Live:** https://solve-animations-web.vercel.app (sign-in with Discord, restricted to Solve staff)

## Features

- **Events** — create, approve or reject, start, pause and stop events, then postpone, cancel or request their deletion
- **Participants** — players apply to an event, hosts accept them, and both sides can ask for time corrections
- **RP calendar** — availability and conflict detection, built around the server's "RP day" instead of the calendar day
- **Staff follow-up** — weekly quotas and reviews, absences, warnings, reports, recruitment and training sessions
- **Stats** — weekly stats and their evolution, leaderboard, per-village stats
- **Discord** — Discord OAuth sign-in, roles synced from the Discord server, automatic announcements, validation requests and reminders

## Architecture

```
apps/
  web/   React 19 + Vite SPA (TypeScript, Tailwind, shadcn/ui, TanStack Query)
  bot/   Discord bot (discord.js v14 + Fastify HTTP service)
supabase/
  migrations/  PostgreSQL schema, RLS policies and functions
  functions/   Edge Functions (Deno), where all the business logic lives
```

- The SPA is static and only talks to Supabase: Auth (Discord OAuth, PKCE), Edge Functions and Realtime.
- The Edge Functions write to Postgres and call the bot over HTTP (shared secret) when something must be posted on Discord.
- The bot runs on its own server and posts to the Discord channels.

## Running it locally

Requirements: Node.js 20+, pnpm 9+, a Supabase project and a Discord application with a bot.

```bash
pnpm install
cp apps/web/.env.example apps/web/.env   # fill in the Supabase URL, anon key and Discord role IDs
pnpm dev                                 # web app on http://localhost:5173
```

Backend:

```bash
supabase db push                    # apply the migrations
supabase functions deploy           # deploy the Edge Functions
supabase secrets set BOT_WEBHOOK_URL=... BOT_WEBHOOK_SECRET=... DISCORD_GUILD_ID=... ANIMATION_REMINDER_SECRET=...
```

Bot (`apps/bot/.env`): `DISCORD_BOT_TOKEN`, `DISCORD_GUILD_ID`, the channel IDs (`DISCORD_ANNOUNCE_CHANNEL_ID`, `DISCORD_VALIDATION_CHANNEL_ID`, `DISCORD_REPORTS_CHANNEL_ID`), the role IDs (`ROLE_*`), `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `BOT_WEBHOOK_SECRET`, `BOT_PORT` and `APP_PUBLIC_URL`.

```bash
cd apps/bot
pnpm dev
```

## License

[MIT](LICENSE)
