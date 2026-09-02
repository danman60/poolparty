
## From SYSADMIN — 2026-09-01 15:37 ET

### Supabase RLS disabled — 3 table(s) world-writable

- `poolparty.pools`
- `poolparty.pool_snapshots`
- `poolparty.tokens`

Own schema `poolparty`, still exposed via PostgREST. `tokens` is the one to check first.

**Verified with the PUBLIC anon key** — `GET /rest/v1/<table>?select=*&limit=1` returned HTTP 200, and
`role_table_grants` shows `anon` holds full read+write privileges with RLS OFF. Readable and writable from
the public internet by anyone holding the anon key (which ships in client apps by design).

**Fix:** `ALTER TABLE <t> ENABLE ROW LEVEL SECURITY;` + policies matching the real access path.
WARNING: do NOT blanket-enable — RLS with no policy denies everything and breaks anon-key readers. Trace
each table's caller (service-role = unaffected, anon = needs a policy) first.

Source: Supabase advisor email 2026-09-01 15:25 UTC + `get_advisors(security)` on CC&SS. Routed by SYSADMIN.

---
