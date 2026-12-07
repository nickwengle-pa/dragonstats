# Dragon Stats

High school football play-by-play tracking. React 19 + TS + Vite + Tailwind,
Supabase (Postgres/Auth), PWA. Stats come from `packages/football-stats-engine`
(a `file:` dep that ships a prebuilt `dist/` — no build step, don't try to
compile it).

Primary use is one person in a press box on an iPad recording a live game.
Entry speed and not silently mis-crediting a player are the two things that
matter most; optimize for those over elegance.

## Verify loop

```
npm test          # then
npm run build     # tsc -b, then the PWA/service worker regenerates, so run it
```

The deploy runs `npx tsc -b` and `npm test` before it ships anything, so a red
test blocks the release. `npm test` is 15 script-style suites run as
`node file.test.ts` (Node 24, as CI uses) followed by `vitest run`. Vitest
picks up `src/**/*.spec.ts(x)` on its own; a new `*.test.ts` runs only once it
is added by hand to the `test` script in `package.json`.

Dev server: `preview_start` with `dragonstats` (the entry lives in the
user-level `D:\APPS\.claude\launch.json`, not this repo's), app at
`http://localhost:5174/` — served from the root since the move to
dragonstats.app. It used to sit under `/dragonstats/` on github.io, so treat
any surviving reference to that prefix as stale.

**Claude CAN log in, against the local stack.** `npx supabase start` brings up
Supabase in Docker and `.env.local` points the app at `127.0.0.1:54321`, so the
whole game screen is testable end to end — including auth, RLS and email (local
mail lands in Mailpit on :54324). Production remains unreachable and untestable
from here. Reset the sandbox with `npx supabase db reset`.

Push to `main` auto-deploys to GitHub Pages. Don't push unless asked.

**A deploy does not touch the database.** `supabase/migrations/` is the schema,
but nothing applies a migration to production: each one is run there by hand
(SQL editor or the Supabase connection), and production's migration history
only lists the ones applied through the connection, so it cannot tell you what
is live. Check the live catalog instead. `supabase/tests/*.sql` run with psql
against the local stack and roll everything back.

## Architecture notes that aren't obvious

- **Tags that can't be foreign keys live in `play_data` JSONB.** Opponent
  players (`opp_tagged`) and unrostered "pending" players (`pending_tagged`)
  have no `players` row, so they can't go in `play_players`. They ride in
  `play_data` and are rebuilt into `PlayRecord.tagged` on load. A bonus: they
  sync offline for free. `isRosterTag()` in `components/game/types.ts` gates
  every `play_players` write — a pending tag reaching that insert violates the
  FK and fails the whole save.
- **Game state is derived, not stored.** `rebuildPlaySituations` +
  `replayLiveGame` recompute down/distance/spot/score from the play list on
  every change. Editing play 12 re-chains 13 onward. Prefer full replay over
  patching state. Every play carries `next_*` after a recalc, but those are
  caches: only a `manual_override` or `penalty_enforced` source is read back
  (`getAuthoritativeNextSituation`). Honouring every stored next is what used
  to stop an edit one play downstream.
- **Manual overrides must outrank the engine — relative to their play.** A
  stated next spot travels with its play (`carryOverride`): if an upstream edit
  moves the play's start, its end moves the same distance, and "offense kept
  it / defense got it" survives a change of who had the ball. A hand-set
  *start* — the scoreboard's ball/down/distance buttons, the Film Chart
  situation editor — is `play_data.start_override` and is absolute.
  `markHandSetStarts` reads the unflagged ones off stored rows on load.
- **An edit must not drop a hand-typed next spot.** The editor opens a flag on
  the operator's spot when it differs from the rules (the Adjust sheet stores
  a "manual" spot even when merely confirmed, so equal ones stay computed).
  Where the editor has no spot control — turnovers, blocked kicks, declined
  flags — `resolveEditedNextSituation` keeps the spot unless the edit moved the
  play's outcome. Both edit-save paths go through it.
- **The Film Chart writes spots too.** An edit there re-chains and writes the
  later plays back (`rechainStoredPlays`), same as the game screen; reports
  read the stored spots.
- **Writes are write-ahead, not enqueue-on-failure.** `insertPlay` caches the
  play AND its sync intent in ONE IndexedDB transaction *before* touching the
  network, and deletes the intent only once the server has the row. The old
  shape — cache, try, enqueue if that failed — left a window on every snap
  where the play existed only on the device with no record it was owed to the
  server. Any new write path must write ahead the same way. Edits
  (`updatePlayFull`), deletes (`deletePlay`), the re-chain write-back and the
  games row all do now.
- **A play and its credits are one server-side transaction.**
  `save_play_with_players` (RPC) upserts the play and replaces `play_players`
  together. Passing no players means "leave the credits alone" — a
  situation-only patch must not wipe who was involved. Callers fall back to the
  old three-request path only while the function is missing, which is the gap
  between deploying a build and applying its migration.
- **Access is program membership.** Every table is scoped through
  `program_members`; a signed-in account with no membership sees nothing.
  Coaches join with an invite code (`redeem_invite_code`). Supabase Auth
  sign-ups must stay ENABLED — the code is the gate, not the sign-up form.

## Gotchas — these have each cost real time

- **Never rewrite source files with PowerShell `Get-Content | Set-Content`.**
  PS 5.1 reads BOM-less UTF-8 as CP1252 and re-encodes it, double-encoding
  every em dash, arrow and box-drawing char. It corrupted three files in one
  session. Use the Edit tool, or `node` with explicit encoding.
  `Set-Content -Encoding utf8` also adds a BOM; strip it.
- **Some files are CRLF** (git checked them out that way during a merge).
  String anchors containing `\n` silently fail to match. Split on `/\r?\n/`
  and rejoin with the detected EOL.
- **Tailwind can't see interpolated class names.** `grid-cols-${n}` compiles to
  nothing and fails silently as a collapsed layout. Use literal lookups, and
  confirm new arbitrary/opacity variants actually emitted before trusting them.
- **`surface.card`, `dragon-primary` etc. are Tailwind tokens, not CSS
  variables.** `var(--surface-card)` always falls through to its fallback.
- **`.screen` is `min-h-dvh`.** A screen that wants an inner scroll region must
  add `h-dvh overflow-hidden` itself, plus `min-h-0` on the flex child —
  otherwise the page grows and the whole thing scrolls as one.
- **This codebase has a habit of fully-built UI that was never wired up.**
  Three were found in one session (the penalty picker, the tackler step, a
  situation adjuster). If a feature seems like it should already exist, grep
  for it before building it.
- **On Supabase, `REVOKE ... FROM PUBLIC` does not take a function away from
  `anon`.** The platform grants EXECUTE on every new public function to `anon`
  by name, so a new function needs `REVOKE EXECUTE ... FROM PUBLIC, anon`, and
  a new policy needs `TO authenticated`. A policy with no TO clause applies to
  anon too and calls its helper functions on the signed-out keep-warm read,
  which then fails with 42501 instead of coming back empty. 27 functions and
  47 policies had drifted that way before `advisor_cleanup`;
  `supabase/tests/advisor_cleanup.sql` checks both.

## Conventions

- Roles resolve to a roster via `roleUsesOpponentRoster()` in
  `components/game/playEntryRules.ts` — one helper that every roster choice
  goes through; don't decide it inline. The tricky cases are `returner`
  (opposite of possession, unless the kicking team recovers an onside kick) and turnovers, where possession
  flips mid-play so the offense that gave it away makes the tackle.
- Amber in the play-entry modal means "not a confirmed pick" — a carried-over
  player or an unrostered jersey. Keep that consistent.
- Commit messages explain *why*, especially for a non-obvious fix. Several
  bugs here were subtle enough that the reasoning is the valuable part.

## Agent skills

Matt Pocock's skills live in `.claude/skills/` (see its README for the source
and how to update them).

### Issue tracker

GitHub Issues on nickwengle-pa/dragonstats. Cloud sessions use `gh api`, not
`gh issue`. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels: `needs-triage`, `needs-info`, `ready-for-agent`,
`ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root, created
when first needed. See `docs/agents/domain.md`.
