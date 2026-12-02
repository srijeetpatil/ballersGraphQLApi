# Pickup Mode Backend Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make the pickup-mode GraphQL surface the client already calls real, so a player with no club can find a game, join it, host one, and have it finish.

**Architecture:** A pickup game is a `play.matches` row with `match_type = 'PICKUP'` and a 1:1 `play.pickup_games` sidecar; a club open spot is an ordinary club match with `open_spots` set. Both kinds are therefore `matches` rows, so `findGames` is one query and ratings, attendance and alerts keep their foreign keys. Game state is derived on read, never stored.

**Tech Stack:** Node 22, `graphql` 14 via `buildSchema` + `makeExecutableSchema`, raw `pg` pool, knex for migrations only, PostGIS, Firebase Functions v2 (`onRequest`).

**Spec:** `docs/superpowers/specs/2026-12-01-pickup-mode-backend-design.md` — read it first; this plan argues from it and does not repeat its reasoning.

**Branch:** `feat/pickup-mode-backend`, in the `functions` submodule, based on `release-v0.12.0`.

## Global Constraints

- **No test suite, by standing preference.** Never scaffold `test/` or add a test runner. Every task's verification is a command whose output is checked by eye, as written in that task.
- **Run everything under Node 22** (`.nvmrc` is `22`, `engines.node` is `22`). The shell default is **v16.17.1**, which is too old — `nvm use` first or every script fails on syntax.
- **Schema changes are knex migrations only**, never hand-run DDL. Every migration needs a `down` that works; it is run and checked in the same task that adds it.
- **One database, and it is production** (`knexfile.js` has only a `production` env). 49 matches, 18 players, 13 clubs, 4 venues. Decided 2026-12-01: treat it as the dev environment. Nothing destructive, every write absolute and re-runnable.
- **Queries use the raw `pg` pool** in `graphql/config/dbConfig.js`. Knex is a devDependency and must stay out of the function bundle.
- **No new npm dependencies.**
- **`message` on every mutation result is shown to the player verbatim.** Model: `"This venue is closed and can't be used for a match. Please pick another venue."` Never a column name, a code, or a developer's sentence.
- **Never send `rating: 0`** for an unrated player — null, so the client falls back to `level`.
- **Per-viewer fields** (`viewerHasJoined`, `viewerIsHost`, `distanceMetres`, `whatsappUrl`, `reliability`) resolve off `context.viewerScope`, **never** through the module-level DataLoaders in `graphql/dataloaders/` — those are keyed by entity id and shared across requests in a warm instance.
- **Field names come from the client's `gql` documents** (`ballers/src/common/modules/PickupGames*.ts`), which win over all prose.

## Verification harness

Set this up once, before Task 1. It is what every later task's verification runs against. Keep it out of the repo — in the session scratchpad.

- [ ] Start the emulator: `cd functions && nvm use && npm run serve`. Note the printed URL for `ballersApiPlay`; it is `http://127.0.0.1:5001/ballers-8ac95/us-central1/ballersApiPlay/graphql` unless the emulator says otherwise. The `auth` function is `ballersApiAuth` at the same shape.
- [ ] Mint a viewer token: `node -e "console.log(require('./graphql/utils/common').generateJWT({id:2}))"`. Player 2 is Srijeet (4 games present, the only account that can host); player 9 is Mbappé (0 games, the not-eligible account); player 16 is Zidane (3 games, the seeded host).
- [ ] Save a shell helper that POSTs a query with `Authorization: Bearer <token>` and pipes through `jq`. Every "Run:" below assumes it.

## Review Focus

Five things the spec requires that no task's primary verification would otherwise reach. Each has a check added to the task that owns the code.

1. **A club match whose opponent has not accepted must not be advertised to strangers.** `MATCH_AWAITING_OPPONENT_RESPONSE` is the single most common status in the database (20 of 49 rows) and none of the non-go-ahead statuses sets `cancelled_at`. Checked in Task 14.
2. **`getMyPendingRatings` must still answer once a pickup rating exists.** The non-null `TeamData!`/`String!` fields make this an all-or-nothing break for every user, club games included. Checked in Task 2 and again in Task 23.
3. **Two players racing for the last spot.** One wins, one gets player-facing copy, `spotsFilled` never exceeds `totalSpots`. Checked in Task 5.
4. **`timeOfDay` bands are local time.** A 21:30 IST kickoff is 16:00 UTC and would land in `AFTERNOON` if the hour is extracted without `AT TIME ZONE 'Asia/Kolkata'`. Checked in Task 13.
5. **Re-recording attendance must not stack `NO_SHOW` events.** The correction path is the normal case — a host fixing a mistake — and duplicate events silently push a player into a 14-day cooldown. Checked in Task 22.

---

## File structure

| File | Responsibility |
|---|---|
| `migrations/2026120*_*.js` | Nine migrations, one concern each |
| `graphql/schema/Play.js` | Modify: nullability, pickup types, inputs, new fields |
| `graphql/schema/Auth.js` | Modify: `setMyPlayLevel`, `play_level` on `PlayerBasicDetails` |
| `graphql/utils/gameState.js` | Create: state derivation, mirror of the client's `matchTimePhase.ts` |
| `graphql/utils/gameFilters.js` | Create: the shared `findGames` / `joinGame` predicate builder |
| `graphql/utils/reliability.js` | Create: reliability reads, cooldown and host-block rules |
| `graphql/model/PickupModel.js` | Create: all pickup and open-spot SQL |
| `graphql/resolvers/Play/PickupGames.js` | Create: create/update/cancel/join/leave/remove, `getPickupGameById` |
| `graphql/resolvers/Play/FindGames.js` | Create: `findGames`, `getGamesNearMe`, facets |
| `graphql/resolvers/Play/Reports.js` | Create: game and player reports, admin queues, `confirmGameHappened` |
| `graphql/resolvers/Play/Eligibility.js` | Create: `canIHostPickupGame`, `getPlayerMiniProfile` |
| `graphql/model/PlayModel.js` | Modify: `createMatchInDB`, `createRatingAssignmentsInDb`, roster reads |
| `graphql/resolvers/Play/MatchResults.js` | Modify: `validateRosters`, `recordPickupAttendance` |
| `graphql/utils/alertScopes.js` | Modify: the pickup alert bucket |
| `scripts/seed-pickup-games.js` | Create: the six games, rosters and accounts |

Following how `Venues.js` was split out, rather than growing `Mutations.js` and `Queries.js` past 1000 lines.

---

# Slice 1 — club open spots

### Task 1: Schema migrations for open spots and rosters

**Files:**
- Create: `migrations/20261203100000_pickup_match_shape.js` (M1)
- Create: `migrations/20261203100100_matches_open_spots.js` (M3)
- Create: `migrations/20261203100200_player_match_map_pickup.js` (M5)
- Create: `migrations/20261203100300_create_reliability_events.js` (M6)
- Create: `migrations/20261203100400_pickup_indexes.js` (M8)

**Interfaces:**
- Produces: the columns and constraints every later task writes to. Column names exactly as the spec's Schema section lists them.

M6 is pulled forward from the spec's slice 4 on purpose: `joinGame`'s guard ladder is one piece of code and the cooldown guard reads `reliability_events`, so building it later would mean writing `joinGame` twice.

- [ ] **Step 1: Write the five migrations** per the spec's M1, M3, M5, M6, M8. Named CHECK constraints in every case, so a violation says which rule broke and `down` can drop them by name — follow `migrations/20261123100100_extend_venues.js`, which does this.

- [ ] **Step 2: Verify the existing 49 rows satisfy every new constraint before applying**

Run: a `SELECT` counting rows that would violate `matches_match_type_check` and `matches_pickup_shape_check`.
Expected: `0` for both. If not, stop — do not migrate.

- [ ] **Step 3: Apply, then roll back, then re-apply**

Run: `npm run migrate:latest`, then `npm run migrate:rollback`, then `npm run migrate:latest`.
Expected: all three succeed, and after the rollback the `play.matches` column list matches what it was.

- [ ] **Step 4: Commit**

### Task 2: GraphQL nullability, so a pickup row cannot break club reads

**Files:**
- Modify: `graphql/schema/Play.js` — `Match.homeTeam`, `Match.awayTeam`, `Match.clubId`, `Match.homeTeamJerseyColor`, `Match.awayTeamJerseyColor`, `Match.paymentMode`

**Interfaces:**
- Produces: a `Match` type a pickup row can be served through.

The columns are already nullable; only the schema lies. Nothing is inserted to paper over it — a placeholder jersey colour on a pickup game would be storing a fact that is not true.

- [ ] **Step 1: Drop the `!` from those six fields.** Leave `TeamData.__resolveType` alone: it is never called for a null.

- [ ] **Step 2: Verify club reads are unchanged**

Run: `getMatchById` for an `INTER_CLUB` match and an `INTRA_CLUB` match, and `getPlayerMatches` for player 2.
Expected: same field values as before the change, no nulls appearing where data exists.

- [ ] **Step 3: Verify the rating query still answers** (Review Focus 2)

Run: `getMyPendingRatings` as player 2.
Expected: answers without error. This is the baseline the same check in Task 23 is compared against.

- [ ] **Step 4: Commit**

### Task 3: `createMatch` accepts open spots

**Files:**
- Modify: `graphql/schema/Play.js` — `createMatchInput` gains `openSpots: Int`, `guestTeam: String`
- Modify: `graphql/model/PlayModel.js` — `createMatchInDB`

**Interfaces:**
- Consumes: Task 1's `matches.open_spots`, `matches.guest_team`.
- Produces: club matches that carry open spots, which Task 5 lets players join and Task 14 lists.

- [ ] **Step 1: Add the two input fields and persist them** in the existing `INSERT`. `guestTeam` is stored only for `INTRA_CLUB` and ignored otherwise — for `INTER_CLUB` guests always play for the club that opened the spots.

- [ ] **Step 2: Refuse open spots that overflow the format.** `getMaxPlayersPerSide` in `MatchResults.js:109` is the format prefix (`7` for `7v7`). Refuse at create time with player-facing copy, rather than letting `ROSTER_TOO_LARGE` strand a completed game at result time.

- [ ] **Step 3: Verify**

Run: `createMatch` with `openSpots: 2` on a `7v7` `INTER_CLUB` match; then one with `openSpots: 9`.
Expected: the first returns `status: true` and the row carries `open_spots = 2`; the second refuses with copy naming the limit.

- [ ] **Step 4: Verify the untouched path**

Run: `createMatch` with no `openSpots` at all.
Expected: `status: true`, `open_spots` null. GraphQL validates input objects strictly, so this also proves the client's current payload still works before `SEND_OPEN_SPOTS` flips.

- [ ] **Step 5: Commit**

### Task 4: Guests survive the club result path

**Files:**
- Modify: `graphql/resolvers/Play/MatchResults.js` — `validateRosters` (:146-158)
- Modify: `graphql/schema/Play.js` — `Player` gains `isGuest: Boolean`
- Modify: `graphql/resolvers/Play/Queries.js` — the `playersHome`/`playersAway` row mapping

**Interfaces:**
- Produces: `Player.isGuest`, which the client adds to `MATCH_DETAILS_FIELDS` to render the Guest tag.

This is the one task that touches the flow all 49 live matches use. Without it a guest cannot be recorded: including them trips `ROSTER_NOT_MEMBERS`, excluding them writes `played = false` — a silent no-show.

- [ ] **Step 1: Widen the membership check** so a submitted id passes when it is a club member **or** has `joined_as_guest = true` on that match. Written as a widening, so the refusal still fires for a genuine non-member.

- [ ] **Step 2: Expose `isGuest`** from `player_match_map.joined_as_guest` on the roster reads.

- [ ] **Step 3: Verify the guest can be recorded**

Run: on a club match with a guest on the roster, `recordMatchResult` including the guest's id.
Expected: `status: true`, and the guest's `player_match_map.played` is `true`.

- [ ] **Step 4: Verify a true non-member is still refused**

Run: `recordMatchResult` including a player who is neither a member nor a guest.
Expected: refused with the existing `ROSTER_NOT_MEMBERS` copy.

- [ ] **Step 5: Commit**

### Task 5: `joinGame`

**Files:**
- Create: `graphql/model/PickupModel.js` — `joinGameInDb`
- Create: `graphql/resolvers/Play/PickupGames.js` — `joinGame`
- Create: `graphql/utils/reliability.js` — `getNoShowCooldown`, `countFinishedGames`
- Modify: `graphql/schema/Play.js` — `joinGame(gameId: ID!): Confirmation!`
- Modify: `graphql/resolvers/Play/index.js` — wire it

**Interfaces:**
- Consumes: Task 1's roster columns and `reliability_events`.
- Produces: `joinGameInDb(playerId, gameId)` → `{status, message}`. Task 10's `viewerHasJoined` reads the rows it writes.

- [ ] **Step 1: Implement the guard ladder** in one `withTransaction`, with `SELECT ... FROM play.matches WHERE id = $1 FOR UPDATE` first and the spot re-count **last, under the lock**. The nine guards, their order and their player-facing refusals are the spec's `joinGame` section. Guard 2 is the `match_status = 'MATCH_TEAM_SELECTION'` whitelist. The phone-verified guard is deliberately not built.

- [ ] **Step 2: Write the roster row.** Pickup: `club_id` null, `joined_as_guest` false. Club open spot: `joined_as_guest` true and `club_id = matches.home_team` for `INTER_CLUB`, or the temp team id named by `guest_team` for `INTRA_CLUB`. **`home_team`, not `club_id`** — everything downstream keys on the side. No `auth.player_club_map` row is written.

- [ ] **Step 3: Verify a guest join**

Run: `joinGame` on the Task 3 match as player 9 (not a member of that club).
Expected: `status: true`; `player_match_map` has `joined_as_guest = true` and `club_id = home_team`; `auth.player_club_map` has no new row.

- [ ] **Step 4: Verify each refusal** — already joined (returns `status: true`, "You're already in this game"), after kickoff, removed, overlapping game, and the 2-game cap as player 9.
Expected: each returns the player-facing copy, none leaks a column name.

- [ ] **Step 5: Verify the race** (Review Focus 3)

Run: two `joinGame` calls fired concurrently for the last remaining spot.
Expected: exactly one `status: true`; `spotsFilled` equals `totalSpots` and never exceeds it.

- [ ] **Step 6: Commit**

---

# Slice 2 — the pickup game entity

### Task 6: Pickup sidecar and player fields

**Files:**
- Create: `migrations/20261203110000_create_pickup_games.js` (M2)
- Create: `migrations/20261203110100_players_pickup_fields.js` (M4)

- [ ] **Step 1: Write both migrations** per the spec's M2 and M4 tables, including the `whatsapp_url` prefix CHECK, the `min_players <= total_spots` CHECK and the `cancelled_at`/`cancel_reason` pairing. Nothing duplicated from `matches` — no `description`, `venue_id`, `format` or kickoff columns.

- [ ] **Step 2: Apply, roll back, re-apply.** Expected: all three succeed.

- [ ] **Step 3: Commit**

### Task 7: State derivation

**Files:**
- Create: `graphql/utils/gameState.js`

**Interfaces:**
- Produces: `deriveGameState(match, pickup, spotsFilled, totalSpots, now)` → one of `OPEN | FULL | CANCELLED | STARTED | FINISHED | UNCONFIRMED`, and `RESULT_WINDOW_HOURS = 24`, and `isResultWindowOpen(match, now)`.

A mirror of the client's `src/common/utils/matchTimePhase.ts`, named in a comment at the top so the duplication is visible. The window is 24 hours **from kickoff**, not from the end — that is what the client does.

- [ ] **Step 1: Implement the priority ladder** exactly as the spec's table orders it: `CANCELLED`, `FINISHED`, `UNCONFIRMED`, `STARTED`, `FULL`, `OPEN`. A `CLUB_OPEN_SPOT` derives `CANCELLED` and `FINISHED` from `match_status` instead of `cancelled_at`, per the spec's club-open-spot table.

- [ ] **Step 2: Verify against the ladder**

Run: a script calling `deriveGameState` with one fixture per branch, including a cancelled game that is also full, and a past game with no result.
Expected: `CANCELLED` wins over `FULL`; the past unrecorded game is `UNCONFIRMED`.

- [ ] **Step 3: Commit**

### Task 8: The pickup GraphQL types

**Files:**
- Modify: `graphql/schema/Play.js`

**Interfaces:**
- Produces: `FindableGame`, `GameHost`, `GamePlayer`, `PlayerReliability`, `PickupGameDetails`, `PlayerMiniProfile`, `GameFacet`, `FindGamesFacets`, `FindGamesResult`, `GamesNearMeResult`, `HostEligibility`, `CreatePickupGameResult`, and the inputs. Every later task resolves against these names.

- [ ] **Step 1: Add the types**, field-for-field against `ballers/src/common/modules/PickupGamesTypes.ts` and the selections in `PickupGamesQueries.ts`. Reuse the existing `Venue` and `Club` types for the card's `venue` and `club` selections rather than defining parallel ones.

- [ ] **Step 2: Add the inputs.** `findGamesInput` declares all nine keys `FindGamesFilters` carries, because the client sends the whole object. `createPickupGameInput.venueId` is **`ID!`, not `Int!`** — it comes from `searchVenues`, so it arrives as a string. `updatePickupGameInput`, `reportGameInput` and `reportPlayerInput` are the shapes the spec defines, since no client call site pins them.

- [ ] **Step 3: Verify the documents validate**

Run: each document in `PickupGamesQueries.ts` and `PickupGamesMutations.ts`, verbatim, against the emulator.
Expected: no "Cannot query field" or "Unknown argument" errors. Resolver absence showing as null is fine at this stage.

- [ ] **Step 4: Commit**

### Task 9: `createPickupGame`

**Files:**
- Modify: `graphql/model/PickupModel.js` — `createPickupGameInDb`
- Modify: `graphql/resolvers/Play/PickupGames.js`

**Interfaces:**
- Consumes: Task 6's sidecar, Task 8's input.
- Produces: `{status, message, gameId}`.

- [ ] **Step 1: Insert the match and the sidecar in one transaction.** `match_type = 'PICKUP'`, `club_id`/`home_team`/`away_team` null, and **`match_status = 'MATCH_TEAM_SELECTION'`** — borrowed because the existing result path is gated on it; the borrow gets a comment at the insert site, since the name says "team selection" and a pickup game has no teams. Re-use the `FOR SHARE` venue pickable check `createMatchInDB` already does, with the same `VENUE_NOT_PICKABLE` copy.

- [ ] **Step 2: Insert the host's roster row when `hostIsPlaying`**, so `spotsFilled` is always a plain count and no special case appears later.

- [ ] **Step 3: Enforce eligibility** against `GAMES_REQUIRED_TO_HOST` and `getHostBlock` in `graphql/utils/reliability.js` (Task 5 created that file), so this task has no dependency on Task 17 — Task 17 exposes the same rules as a query and must read them from here rather than restating them.

- [ ] **Step 4: Verify**

Run: `createPickupGame` as player 2 with the client's exact `toCreatePickupGameInput` payload; then as player 9; then with a `CLOSED` venue id.
Expected: first returns a `gameId`; second refuses on eligibility; third refuses with the venue copy.

- [ ] **Step 5: Verify the row shape**

Run: `SELECT` the new match and its sidecar.
Expected: both `home_team` and `away_team` null, `club_id` null, sidecar `total_spots` = `playersPerSide * 2`, and the host on the roster.

- [ ] **Step 6: Commit**

### Task 10: `getPickupGameById`

**Files:**
- Modify: `graphql/model/PickupModel.js` — `getGameByIdFromDb`
- Modify: `graphql/resolvers/Play/PickupGames.js`

**Interfaces:**
- Consumes: Task 7's `deriveGameState`, Task 5's roster rows.
- Produces: the details shape Task 12 and Task 20 reuse for roster rendering.

Two branches: a pickup game off the sidecar, and a **club open spot**, which has no sidecar row.

- [ ] **Step 1: Implement the pickup branch**, including the per-viewer fields. `whatsappUrl` is null unless the viewer has joined or hosts. `reliability` is null unless the viewer is that player or hosts/organises a game they are on. `rating` is null until unlocked — never `0`.

- [ ] **Step 2: Implement the club-open-spot branch** per the spec's table: `players` is **guests plus the organiser only**, `state` from `match_status` and the window, `cancelReason` null, `whatsappUrl` null, `minPlayers` null, `level` the constant `'MIXED'`.

- [ ] **Step 3: Verify per-viewer gating**

Run: `getPickupGameById` on a pickup game the viewer has **not** joined, then as a joined player, then as the host.
Expected: `whatsappUrl` null for the first, set for the other two; `reliability` null on every roster row for the first two, populated for the host.

- [ ] **Step 4: Verify the club-open-spot branch**

Run: `getPickupGameById` with the Task 3 match's id, as a non-member.
Expected: `players` holds the organiser and the guests and **no other club members**; `spotsFilled` agrees with the list; `level` is `MIXED`.

- [ ] **Step 5: Commit**

### Task 11: `updatePickupGame`, `cancelPickupGame`, and the goal guards

**Files:**
- Modify: `graphql/model/PickupModel.js`, `graphql/resolvers/Play/PickupGames.js`
- Modify: `graphql/resolvers/Play/MatchResults.js` — `addMatchGoal`, `removeMatchGoal`

- [ ] **Step 1: `updatePickupGame`** — host only. `total_spots` may not drop below `spotsFilled`. A date, time or venue change sets `rescheduled_at`; a venue change re-runs the `FOR SHARE` pickable check.

- [ ] **Step 2: `cancelPickupGame`** — host only, before the game finishes. Sets `cancelled_at` and `cancel_reason`, and writes a `HOST_LATE_CANCEL` reliability event when inside 6h of kickoff.

- [ ] **Step 3: Refuse `addMatchGoal` and `removeMatchGoal` on a `PICKUP` match.** Teams are picked on the ground and switch during the game, so a scorer attributed to a `teamId` is a fact the app cannot know.

- [ ] **Step 4: Verify**

Run: shrink `totalSpots` below `spotsFilled`; move the kickoff and check `rescheduled_at`; cancel inside 6h and check the event; `addMatchGoal` on a pickup game.
Expected: refusal, timestamp set, one `HOST_LATE_CANCEL` row, and player-facing refusal on the goal.

- [ ] **Step 5: Commit**

### Task 12: `leaveGame` and `removePlayerFromGame`

**Files:**
- Modify: `graphql/model/PickupModel.js`, `graphql/resolvers/Play/PickupGames.js`

- [ ] **Step 1: `leaveGame`** — allowed any time before kickoff; sets `left_at`, soft-deletes the row, frees the spot. Writes `LATE_DROP` when inside 6h of kickoff, **unless** `rescheduled_at` is within the last 24h — a host who moved the game owes everyone a free exit. A host may not leave their own game; they cancel it.

- [ ] **Step 2: `removePlayerFromGame`** — host only, before kickoff. Sets `removed_by` and `removal_reason`, writes `REMOVED_BY_HOST`, and bars rejoining through Task 5's guard 5.

- [ ] **Step 3: Verify the reschedule grace**

Run: leave inside 6h on an untouched game, then on a game rescheduled an hour ago.
Expected: one `LATE_DROP` row from the first, none from the second.

- [ ] **Step 4: Verify removal is not rejoinable**

Run: remove player 9, then `joinGame` as player 9.
Expected: refused with the removal copy, not a spots error.

- [ ] **Step 5: Commit**

### Task 13: Pickup alerts

**Files:**
- Modify: `graphql/utils/alertScopes.js`, and the mutation paths from Tasks 11 and 12

- [ ] **Step 1: Add a fifth bucket, `PICKUP_TYPES`, which `buildAlertScopeClause` deliberately does not join.** Not the player-only bucket: that one is matched unscoped (`OR type = ANY($playerOnly)`) and would push pickup alerts into the club notifications feed of every player who has a club, with no title mapping on the client and so a generic fallback title.

- [ ] **Step 2: Write alert rows** on cancel, reschedule, removal and guest-joined.

- [ ] **Step 3: Verify nothing leaks**

Run: `getPlayerAlertsForClub` for a club player after a pickup cancellation alert exists.
Expected: the pickup alert does **not** appear. The row exists in `alerts.alerts`.

- [ ] **Step 4: Commit**

---

# Slice 3 — find and filter

### Task 14: The shared predicate builder

**Files:**
- Create: `graphql/utils/gameFilters.js`

**Interfaces:**
- Produces: `buildGameFilterPredicate(filters, {includePlace})` → `{clause, params}`. Task 15 and Task 16 both call it; Task 5's joinability guard shares its status whitelist.

- [ ] **Step 1: Implement the base predicate** — not deleted, joinable kind, `match_status = 'MATCH_TEAM_SELECTION'`, not cancelled or hidden, `match_start_time >= GREATEST(now(), dateFrom)` and `<= dateTo`, plus `level` and `kind`. A pickup game's `level` comes from the sidecar; a club open spot's is the `'MIXED'` constant, so the `level` filter must not silently drop club matches.

- [ ] **Step 2: Implement the place branches** — `ST_DWithin(v.geog, origin, radiusMetres)` when coordinates **and** a radius arrive; else `v.locality = ANY($localities)`; else unfiltered. Without coordinates the radius is meaningless and is ignored in favour of the locality filter.

- [ ] **Step 3: Implement `timeOfDay`** as `EXTRACT(HOUR FROM match_start_time AT TIME ZONE 'Asia/Kolkata')` against MORNING `[0,12)`, AFTERNOON `[12,17)`, EVENING `[17,21)`, NIGHT `[21,24)`. The timezone is a named constant in this file, not inlined.

- [ ] **Step 4: Verify the status whitelist** (Review Focus 1)

Run: a `SELECT` using the predicate against the live table.
Expected: none of the 20 `MATCH_AWAITING_OPPONENT_RESPONSE` rows, the 5 `MATCH_INVITATION_DECLINED`, the 4 `MATCH_ENDED` or the 1 `MATCH_ABANDONED` appear.

- [ ] **Step 5: Verify the time band is local** (Review Focus 4)

Run: the predicate with `timeOfDay: 'NIGHT'` against a game kicking off 21:30 IST.
Expected: it matches. Under UTC extraction it would be 16:00 and fall in `AFTERNOON` — if it does, the timezone cast is missing.

- [ ] **Step 6: Commit**

### Task 15: `findGames` and its facets

**Files:**
- Create: `graphql/resolvers/Play/FindGames.js`
- Modify: `graphql/model/PickupModel.js` — `findGamesInDb`, `getGameFacetsFromDb`

**Interfaces:**
- Consumes: Task 14's predicate builder, Task 7's state.
- Produces: `FindGamesResult`.

- [ ] **Step 1: Implement the rows query** — one query, `matches LEFT JOIN pickup_games LEFT JOIN venues`, with a `CASE` on `match_type` deciding `kind`, which of `host`/`club` is populated, and where `totalSpots` comes from. Order by `match_start_time ASC`: sorting by distance would put next week above tonight.

- [ ] **Step 2: Implement spot counting per kind** — pickup counts all live roster rows; a club open spot's `totalSpots` is `matches.open_spots` and `spotsFilled` counts **only** `joined_as_guest` rows, so the card reads "0 of 2" rather than counting the club's members.

- [ ] **Step 3: Implement the facets** — the same predicate with the place filter dropped, so day and time still apply. Distance buckets `2000`, `5000`, `10000`, `""` are **cumulative**: a game 1.2 km away counts in all four. With no origin, **omit `distances` entirely** rather than returning four zeros — omission renders no count, while `0` renders "0 games" and is excluded from the empty-state suggestions.

- [ ] **Step 4: Implement `scopeLabel`** — the locality of the venue nearest the origin, or the single filtered locality, else null.

- [ ] **Step 5: Verify against the client's own filters**

Run: `findGames` with the full filter object the client builds, with and without `lat`/`lng`.
Expected: with no coordinates, `facets.distances` is absent and every `distanceMetres` is null; with coordinates, buckets nest (2 km ≤ 5 km ≤ 10 km ≤ anywhere).

- [ ] **Step 6: Verify facets respect day and time**

Run: narrow to one day and `EVENING`, then read a locality facet count.
Expected: the count matches the rows that day, not that locality's total.

- [ ] **Step 7: Commit**

### Task 16: `getGamesNearMe`

**Files:**
- Modify: `graphql/resolvers/Play/FindGames.js`, `graphql/model/PickupModel.js`

- [ ] **Step 1: Implement it** as Task 15's machinery with no facets. `totalCount` is a `COUNT(*)` over the predicate **before** the limit — it drives "See all 6", which the client hides when `totalCount` is not greater than the rows shown.

- [ ] **Step 2: Verify the no-location case**

Run: with `lat`/`lng` null and `radiusMetres: 5000`, `limit: 2`.
Expected: up to 2 games, `scopeLabel` null, `totalCount` greater than the rows returned when more exist. Null coordinates are normal, not an error.

- [ ] **Step 3: Commit**

---

# Slice 4 — eligibility, profiles and reports

### Task 17: `canIHostPickupGame`

**Files:**
- Create: `graphql/resolvers/Play/Eligibility.js`
- Modify: `graphql/utils/reliability.js` — `getHostBlock`

**Interfaces:**
- Consumes: `GAMES_REQUIRED_TO_HOST = 3` and `getHostBlock` from `graphql/utils/reliability.js`, which Task 9 already gates on. This task exposes those rules as a query; it does not restate them.
- Produces: `{canHost, gamesPlayed, gamesRequired, isClubAdmin, blockedReason}`.

- [ ] **Step 1: Implement it.** `gamesPlayed` counts games marked present via the existing `PLAYED_ON_MATCH` predicate, club and pickup alike. `canHost` is (threshold met **or** club admin **or** `can_host_override`), minus the host block (more than 2 `NO_SHOW` in the last 10, more than 1 `HOST_LATE_CANCEL` in 30 days), minus the cap of 2 upcoming hosted games. `gamesRequired` is returned, never hardcoded on the client, so it can be tuned without a release.

- [ ] **Step 2: Keep `blockedReason` null when hosting is merely unearned.** The client shows progress in that case and the reason in the blocked case; conflating them makes a new player read as punished.

- [ ] **Step 3: Verify all three states**

Run: as player 2 (4 games), player 9 (0 games), and player 9 with `can_host_override = true`.
Expected: `canHost` true / false / true; `gamesPlayed` 4 / 0 / 0; `gamesRequired` 3 throughout; `blockedReason` null in all three.

- [ ] **Step 4: Commit**

### Task 18: `getPlayerMiniProfile`

**Files:**
- Modify: `graphql/resolvers/Play/Eligibility.js`, `graphql/utils/reliability.js`

- [ ] **Step 1: Implement it**, including `memberSince` from `auth.players.created_at`. `reliability` resolves only for the player themselves or a viewer who hosts/organises a game that player is on — the `gameId` argument exists so the server decides this, not the client.

- [ ] **Step 2: Report the real `gamesConsidered`**, capped at 10. A player with 4 games says 4, not 10.

- [ ] **Step 3: Verify the privacy rule**

Run: the query for a player, as a stranger, as that player, and as the host of their game.
Expected: `reliability` null, populated, populated.

- [ ] **Step 4: Commit**

### Task 19: `setMyPlayLevel`

**Files:**
- Modify: `graphql/schema/Auth.js` — the mutation, and `play_level` on `PlayerBasicDetails`
- Modify: `graphql/resolvers/Auth/Mutations.js`

On the **`auth`** API, not `play` — it writes the profile, and the client sends `apiName: 'auth'`.

- [ ] **Step 1: Implement it**, rejecting anything outside `CASUAL | MIXED | COMPETITIVE` with player-facing copy. Add `play_level` to the `getPlayerBasicDetails` selection so the client knows whether to ask for a level at join.

- [ ] **Step 2: Verify.** Run: set a valid level, then `'PRO'`. Expected: `status: true` then a refusal; `getPlayerBasicDetails` reflects the stored level.

- [ ] **Step 3: Commit**

### Task 20: Reports, auto-hide and the admin queues

**Files:**
- Create: `migrations/20261203120000_create_game_and_player_reports.js` (M7)
- Create: `graphql/resolvers/Play/Reports.js`

- [ ] **Step 1: Write M7**, copying the `play.venue_reports` shape so the existing admin-queue pattern transfers. Apply, roll back, re-apply.

- [ ] **Step 2: Implement `reportGame` and `reportPlayer`**, plus admin resolvers modelled on `getVenueReviewQueue` / `adminResolveVenueReport`.

- [ ] **Step 3: Implement auto-hide** — count **distinct** reporters per game; at 3 or more set `hidden_at`. A hidden game drops out of `findGames` but stays readable by its host, so they can see what happened rather than watch it vanish.

- [ ] **Step 4: Verify**

Run: three reports from three different players, then one player reporting three times.
Expected: hidden after the first set; **not** hidden by the second, since the count is distinct reporters. The host can still fetch it; `findGames` cannot.

- [ ] **Step 5: Commit**

### Task 21: `confirmGameHappened`

**Files:**
- Create: `migrations/20261203120100_create_game_confirmations.js` (M9)
- Modify: `graphql/resolvers/Play/Reports.js`

- [ ] **Step 1: Write M9** — `play.game_confirmations` with `UNIQUE (match_id, player_id)`, so one answer per player and a re-answer is an upsert. Apply, roll back, re-apply.

- [ ] **Step 2: Implement both branches.** Answerable only by a roster member of an `UNCONFIRMED` game. `false` files a `DID_NOT_HAPPEN` game report, feeding the same auto-hide count, and records `UNCONFIRMED_AS_HOST` against the host. `true` records the answer and **nothing else** — it does not set `result_recorded_at`, because only the host may say who played, and a player confirming the game happened is not a claim about attendance.

- [ ] **Step 3: Verify the prompt closes without lying**

Run: answer `true`, then re-read the game.
Expected: `state` is still `UNCONFIRMED` (nobody recorded it), and a second answer upserts rather than erroring. The prompt closes for that player because their row exists.

- [ ] **Step 4: Commit**

---

# Slice 5 — attendance

### Task 22: `recordPickupAttendance`

**Files:**
- Modify: `graphql/resolvers/Play/MatchResults.js`, `graphql/model/PlayModel.js`
- Modify: `graphql/schema/Play.js` — `recordPickupAttendance(gameId: ID!, presentPlayerIds: [Int!]!): MatchMutationResponse!`

- [ ] **Step 1: Implement it as a dispatcher.** `recordMatchResultInDb` is gated `match_status IN ('MATCH_TEAM_SELECTION','MATCH_ABANDONED')` and sets `'MATCH_ENDED'`; `updateMatchResultInDb` is gated on `'MATCH_ENDED'`. So first recording goes down the record path and a correction goes down the update path — one mutation at the surface, two model paths beneath. A single path would appear to succeed and change nothing on the second call.

- [ ] **Step 2: Write `played`** true for the ids given and false for the rest, and set `result_recorded_at`/`result_recorded_by`. No goals: `home_team_goals` and `away_team_goals` stay **null**, not `0`.

- [ ] **Step 3: Write one `NO_SHOW` event per absent player, once**, guarded on first recording.

- [ ] **Step 4: Verify re-recording does not stack events** (Review Focus 5)

Run: record with a player absent, then re-record with them present, then absent again.
Expected: exactly one `NO_SHOW` row throughout, `played` tracking the last submission. Duplicates here would silently push a player into a 14-day cooldown.

- [ ] **Step 5: Commit**

### Task 23: Pickup rating assignment

**Files:**
- Modify: `graphql/model/PlayModel.js` — `createRatingAssignmentsInDb` (:779)

- [ ] **Step 1: Add a `PICKUP` branch.** The existing code splits teammates from opponents on `player_match_map.club_id`; every pickup roster row has `club_id = NULL`, so `p.club_id === player.club_id` is true for everyone and the current code would silently assign **one** `SAME_TEAM` rating per player instead of two `PICKUP` ones. Branch on `match.match_type === 'PICKUP'` and pick two distinct random other attendees with `relation = 'PICKUP'`. `relation` has no DB constraint, so no migration. The existing idempotency check and insert stay as they are.

- [ ] **Step 2: Verify two assignments per attendee**

Run: record attendance on a seeded past pickup game, then `SELECT` from `play.match_ratings`.
Expected: two rows per attendee, both `relation = 'PICKUP'`, no self-pairs.

- [ ] **Step 3: Verify the rating query survives** (Review Focus 2)

Run: `getMyPendingRatings` as an attendee of that pickup game.
Expected: answers without error, with the pickup assignments included. This is the regression that matters most — compare against the Task 2 baseline. If it errors, a non-null field was missed in Task 2.

- [ ] **Step 4: Commit**

---

# Seed data

### Task 24: `scripts/seed-pickup-games.js`

**Files:**
- Create: `scripts/seed-pickup-games.js`

**Interfaces:**
- Consumes: every mutation and model path above.

Follows `scripts/backfill-venue-coordinates.js`: preview by default, writes only on `--apply`, rejects unknown arguments before touching the database, and re-runnable because every write is absolute.

- [ ] **Step 1: Create the two missing venues** — one Kharghar, one Belapur, `SEED`, `VERIFIED`, locality set, **coordinates null**. Their names come from the project owner; until then use the hand-edited map pattern and skip unnamed rows rather than inventing names. The existing Nerul and Seawoods venues carry games 1, 4 and 5 today.

- [ ] **Step 2: Create the six games** from contract §7, with **kickoff times relative to `now()`**, never fixed dates, or the day sections go stale and "Today" stops being today. Host is player 16; player 2 is the test account and is joined to game 4 only; the WhatsApp link goes on **game 4 only**, so it can be verified null on games 1, 2, 5 and 6.

- [ ] **Step 3: Build game 1's roster** — the host, a player with an unlocked rating, a player with no rating but a level set, and a player with reliability history.

- [ ] **Step 4: Generate the history rather than inserting it.** Create two **past** pickup games and call the Task 22 path with players unticked, so the `NO_SHOW` events and rating rows are produced by the code meant to produce them. Accepted consequence: "1 no-show in 9 games" needs 9 games of history, so `gamesConsidered` reports the real smaller number.

- [ ] **Step 5: Verify idempotency**

Run: `--apply` twice, then `findGames` with no filters.
Expected: six upcoming games, not twelve; and every card footer state reachable — ordinary, below-minimum, club open spot, joined, full, free.

- [ ] **Step 6: Commit**

---

## Handoff to the client

What flips, per contract §9, plus the one item that is not a boolean:

1. `USE_MOCK_PICKUP_DATA` → `false`, and delete `PickupGamesMockData.ts` (after Slice 3).
2. `SEND_OPEN_SPOTS` → `true` (after Slice 1).
3. `isGuest` into the `Player` selection in `MATCH_DETAILS_FIELDS` (after Slice 1).
4. `play_level` into the `getPlayerBasicDetails` selection (after Slice 4).
5. **Not a boolean:** `Match.homeTeam`, `awayTeam`, `clubId`, both jersey colours and `paymentMode` all become nullable, and the client must tolerate nulls in all six **before** Slice 5 deploys, or the first pickup rating errors `getMyPendingRatings` for everyone. A locale key for `relation: 'PICKUP'` should land with it; without one `RatingAssignment.tsx` renders a blank relation line.
6. Three input shapes — `updatePickupGameInput`, `reportGameInput`, `reportPlayerInput` — are defined by the spec, not by a client call site. Build to them.

Still owed by the project owner, blocking nothing: six surveyed lat/lng pairs, and names for a Kharghar and a Belapur ground.
