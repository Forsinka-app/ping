# ping

Calls `GET /health` on the Forsinka `api` Edge Function about every 30 minutes (minutes 11 and 41, UTC).
The function runs one query on the database, so the free Supabase project is not paused, and it fails
with 503 when the archive is stale.

This repository is public on purpose: GitHub does not run scheduled workflows in private repositories
on a free plan. It holds no application code. The only secrets are `SUPABASE_URL` and `PING_SECRET`
(a ping-only secret that can be rotated).

GitHub disables scheduled workflows in a public repository after 60 days without a push. Push a small
commit (for example, edit this file) at least every two months. A disabled workflow can be turned on
again under Actions.
