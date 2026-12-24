# ADR-066 — Cupa Faraonului: an isolated live quiz on the same origin

**Status:** Accepted 2026-12-24 · **Relates to** [ADR-003](003-single-service-on-vps.md) (one
process), [ADR-006](006-monorepo-with-strict-server-web-decoupling.md) (server/web separation),
[ADR-007](007-auth-password-session-cloudflare.md) (owner auth),
[ADR-011](011-alembic-migrations-plain-sql-no-orm.md) (plain-SQL migrations),
[ADR-013](013-web-stays-on-vps-single-origin.md) (single origin),
[ADR-065](065-supabase-data-api-off-deny-all-rls.md) (deny-all RLS) · **Landed as** migrations `024`,
`025`

## Context

A small group plays one round of a private tournament on their phones: 20 to 30 numeric estimates,
30 seconds each, everyone seeing the same thing at the same moment, on hotel Wi-Fi. The address
`https://braindan.cc/cupa-faraonului` is already printed as a QR code, so it is fixed. The guests must
never touch Braindan, whose origin they share. Both repos are public and the organizer plays too, so
neither the names nor the questions may appear in them. This is a side feature, not a step of the
product roadmap.

## Decision

**§1 — Isolation by construction.** Server code lives in `app/cupa/` plus one router under
`/api/v1/cupa-faraonului`. It owns eight `cupa_*` tables with no foreign key to or from a Braindan
table, and never touches the graph, organizer, pipelines or providers. The hard rules on graph
structure and providers therefore do not apply to it; rules 5, 8, 9 and 11 do. `CUPA_ENABLED` is off
by default, and a broken quiz config disables only the quiz.

**§2 — A second HTML entry, not a route in the PWA.** Vite builds `cupa-faraonului/index.html`
separately and Caddy maps the extensionless URL to it, ahead of the SPA fallback. Guests download no
Braindan code, the PWA's boot and login are untouched, and the page has its own title, language and
theme colour. Cost: one Caddy block, mirrored by a few lines in the Vite config for dev.

**§3 — Its own session.** The group code buys an opaque cookie, hashed at rest and scoped to the
quiz's API path. It opens no Braindan endpoint. The host seat also needs a separate host code; picking
the host's name grants nothing. Logging out ends the session and frees the seat in any phase; answers
belong to the seat, so they stay. Only *failed* codes are throttled, because the whole table shares one
hotel address. Writes require a matching `Origin`.

**§4 — Postgres is the arbiter.** Every mutation takes the game's row lock, then settles whatever
phase is due, then judges the request. Phases follow from stored UTC times, so a restart, a second
worker or an empty room changes nothing. A host command states what its screen showed (game, phase,
question, revision) plus an idempotency key; the server alone computes the next question. Joins and
presence move a separate sequence number, so they cannot void a confirmation.

**§5 — Events are hints.** Server-sent events carry only the game id and sequence number, and each
phone then fetches its own snapshot. The snapshot is the single place that decides what a phase may
reveal. Polling every 1.5 s covers lost events, and a timer at each phase boundary lines the phones up.

**§6 — Private content stays private.** Names and codes are deployment secrets. Question sets are
piped into a CLI on the server, versioned and immutable, and pinned when a game starts. Validation
errors and CLI output never include content. The repo has only synthetic demo sets.

**§7 — Sets are data, and the host can start over.** A set defines its own length, rounds, titles and
hints. Several can be loaded under unique names; only the host sees them, and starting a game names
one explicitly, with no default when there is a choice. A reset abandons a started game in any phase
and opens a new lobby with the same seats. It names only the game, not what the screen showed, because
a question closing behind the dialog must not void it. The abandoned game stays stored.

## Consequences

- ✅ The feature can be switched off by configuration, or removed with one migration downgrade.
- ✅ Scoring uses exact decimals; the displayed error is never rounded across a scoring boundary.
- ⚠️ The race-sensitive tests need a real Postgres. A fake store would prove nothing about locks, so
  they are skipped in CI and must be run locally before a change to the engine.
- ⚠️ Uvicorn waits for open streams before its teardown, which would starve Braindan's own cleanup on
  a deploy. When enabled, the quiz therefore hooks the stop signal to end its streams first.
- ⚠️ Scores stay inside this feature. Converting them into tournament points is decided elsewhere.

### Rejected

- ❌ **A route inside the PWA** — it would ship the whole app to guests and change its boot path.
- ❌ **WebSockets** — nothing needs a second upstream channel, and SSE passes the existing proxies.
- ❌ **Game state in process memory** — lost on any restart, and wrong with a second worker.
- ❌ **Questions as a deploy asset or a repo file** — visible to the organizer, or to everyone.
