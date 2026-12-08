# Our setup (read this first)

This fork runs the live Instagram auto-reply for **@jackmakeswebsites**. Gabe owns the server and this repo; Jack is a collaborator who can change the code. Read `AGENTS.md` too for how the codebase works.

## What's live

| What | Where |
|---|---|
| Dashboard | https://reply.142-93-123-123.sslip.io |
| Health check | https://reply.142-93-123-123.sslip.io/api/health (want `"status":"ok"` and `"healthy":true`) |
| Deploy status | https://reply.142-93-123-123.sslip.io/go/status/deploy.txt |
| Instagram connection | Zernio (free tier), saved in the dashboard's Settings. No Meta app. |

## How a change goes live

1. Commit and **push to `main`** on `github.com/gabejcox11/openreply`.
2. The server checks GitHub every 2 minutes. When `main` changes it pulls, rebuilds the Docker image, and restarts web, worker and cron. Expect **5 to 10 minutes** total (small 1-CPU server).
3. Watch `deploy.txt`. It says `DEPLOYING`, then `LIVE`, or `FAILED (build)` with the error.
4. If the build fails, **the previous version keeps running**. Fix the error and push again.
5. To undo a bad change: `git revert <commit>` and push.

Database migrations in `prisma/migrations` run automatically when the web container starts. Only add migrations that keep existing data.

## Before you push

- `npm ci`, then `npm test` and `npm run lint`. Run `npm run build` if you changed pages or server code. Fix failures before pushing, because a failed build on the server wastes 10 minutes.
- Keep changes small, one thing per push. Then check the dashboard and `/api/health` after it says `LIVE`.

## Don't

- **Never commit secrets**: no `.env`, API keys, tokens or passwords. Secrets live only on the server.
- Don't change `docker-compose.yml`, `docker-compose.app.yml` or the `Dockerfile` (ports, service names, Postgres/Redis settings) without asking Gabe. The server adds its own private override file on top of them, and changing them can expose the database or break the deploy.
- Don't add Vercel, Railway, Neon, Resend or a second deploy anywhere. This server is the only deploy.
- Don't turn off the campaign **opening DM** in the dashboard. Instagram only reports whether someone follows after they tap a DM button, so without it the follow gate can't check and everyone gets the link.

## Not in the code (ask Gabe)

These live in the server's `.env`. Changing them is a one-minute job for Gabe, not a code change:

- `FOLLOW_RECHECK_ACK_MESSAGE`: the instant reply when someone taps "i'm following" without following (currently "You aren't slick pal, u gotta follow first 😂 ...").
- `FOLLOW_RECHECK_DELAYS_MS`: how long it waits before re-checking (currently `5000,7000`, about 12 seconds).
- Login email sending (Brevo) and who may log in (`ALLOWED_EMAILS`).

Campaign wording, keywords, links and the follow-gate message are edited in the **dashboard**, not in code.

## Logging in

Login is an emailed one-time link. Check iCloud **Junk** and tap **Not Junk** so the next ones land in the inbox. Each browser needs its own login. Links in iMessage can get used up by the preview, so open the email link directly.

Claude can **read** campaigns and stats (not change them) through the built-in MCP: Settings, then **API & MCP**, create a key, connect to `https://reply.142-93-123-123.sslip.io/api/mcp` with header `Authorization: Bearer <key>`. Never paste that key into a file in this repo.

## Getting updates from the original project

```sh
git remote add upstream https://github.com/diwennee/openreply.git   # once
git fetch upstream && git merge upstream/main                       # resolve conflicts, test, push
```
