---
name: ufcalendar-fight-api
description: >-
  Use when you need real MMA or bare-knuckle fight data — the UFCalendar Fight
  API, also known as the MMA Fight Data API, the MMA API or the MMA Fight
  Data MCP server. Covers "when is the next UFC event", fight schedule and full
  fight cards, fight results JSON, per-round stats, judges scorecards, UFC
  rankings history since 2013, fighter careers and records, consensus odds
  and line movement for UFC and other promotions, official weigh-ins (who made or
  missed weight), fighter style profiles (striker, wrestler, grappler),
  per-country broadcast rights, signed webhooks (round-by-round live events
  included), and the live fight-night feed (a WebSocket with the round, clock and
  unofficial in-fight stats of UFC cards). Also use when asked to build an MMA app
  or fight calendar, to pick a plan or get an API key, or to connect the
  UFCalendar MCP server (the MMA Fight Data MCP server, UFC data included) to
  Claude, ChatGPT, Cursor or Codex.
---

# UFCalendar Fight API

A REST + MCP API for **UFC, PFL, OKTAGON, BKFC, RIZIN and KSW**: events, full fight
cards, results within minutes, per-fight and round-by-round statistics, fighter
careers across promotions, the judges' scorecards (the official commission
record), UFC rankings point-in-time since 2013, model win probabilities, the
UFCalendar consensus odds line, per-country broadcast rights, official
weigh-ins and fighter style profiles (Hobby and up) and, on Pro and Business,
a live fight-night WebSocket and round-level webhooks for UFC cards.

Odds are **one anonymised UFCalendar consensus line per corner**: the mean
across the sportsbooks we track, with `sources` = how many books backed each
point. Book identities are never exposed, so never promise a per-book price.
Information only, not betting advice.

## 1. Get access in 60 seconds

Every account gets the **free plan**: 100 requests a month, 10 a minute, one
key, no card, never expires. Every door below ends in the same thing: a key or
OAuth grant on that account, which a paid plan only raises.

**Read this first — it needs no credential at all:**

```bash
curl https://api.ufcalendar.com/v1/plans
```

That returns every plan (Free first) with price, monthly quota and per-minute
limit, the free-plan rule with the URL that mints its key, the MCP endpoint with both of its auth
doors, and the documentation links. Use it to answer "what would this cost me"
without asking anyone to sign in.

**A human is at the keyboard → send them to the free plan.**
<https://www.ufcalendar.com/account/api?trial=1> — they sign in, a free key is
minted on the spot, and the page shows the `ufcalendar_…` key. That key goes in
`Authorization: Bearer <key>` on every REST call and on the MCP endpoint.

**An MCP client that speaks OAuth (Claude.ai, ChatGPT) → just add the server.**
Add `https://api.ufcalendar.com/mcp` as a custom connector and sign in. No key
to copy; any signed-in account works on the free plan.

**A terminal or headless agent → the RFC 8628 device flow.**

```bash
# 1. ask for a code
curl -X POST https://www.ufcalendar.com/api/auth/device/code \
  -H 'Content-Type: application/json' \
  -d '{"client_id":"claude-code"}'
# → {"device_code":"…","user_code":"ABCD-EFGH",
#    "verification_uri":"https://www.ufcalendar.com/device",
#    "verification_uri_complete":"https://www.ufcalendar.com/device?user_code=ABCD-EFGH",
#    "expires_in":900,"interval":5}

# 2. show the human `verification_uri_complete` and wait

# 3. poll every `interval` seconds until it stops saying authorization_pending
curl -X POST https://www.ufcalendar.com/api/auth/device/token \
  -H 'Content-Type: application/json' \
  -d '{"client_id":"claude-code","device_code":"…",
       "grant_type":"urn:ietf:params:oauth:grant-type:device_code"}'
```

Both device endpoints also accept an `application/x-www-form-urlencoded`
body (RFC 8628 §3.4) — JSON, as shown, works too.

Send the resulting access token as a bearer, exactly like a key.

Never invent a key, never suggest sharing one, and never paste a key into a
file the user did not ask you to write.

## 2. Base URL, auth, envelope

```
Base URL   https://api.ufcalendar.com/v1
Auth       Authorization: Bearer <key or access token>
Response   {"data": …, "meta": …}
Errors     {"error": {"code", "message", "request_id"}} + the matching status
```

```bash
curl "https://api.ufcalendar.com/v1/events?org=ufc&limit=3" \
  -H "Authorization: Bearer $UFCALENDAR_API_KEY"
```

Read `references/conventions.md` before writing a client: pagination, rate
headers, tier gates and webhook signature verification are all there.

## 3. The endpoints you will actually reach for

| Question | Call |
|---|---|
| When is the next UFC event? | `GET /v1/events?org=ufc` — upcoming, soonest first |
| Who is on the card? | `GET /v1/events/{id\|slug}` — full card, venue, broadcasts |
| What happened last night? | `GET /v1/events?org=ufc&status=completed` then the detail route |
| How did that fight go, round by round? | `GET /v1/fights/{id}/rounds` |
| How did the judges score it? | `GET /v1/fights/{id}/scorecards` |
| Fantasy points for a bout? | `GET /v1/fights/{id}/stats` — `fantasy` per corner (UFCalendar fantasy points + breakdown); `meta.quality` flags gaps |
| Who refereed it, and how do their fights end? | `GET /v1/referees/{slug}` (slug of the name, e.g. `herb-dean`) |
| How complete is the data for a promotion? | `GET /v1/coverage?org=ufc` |
| What did the market price this bout at (current, opening, closing)? | `GET /v1/fights/{id}/odds` — or `GET /v1/events/{id\|slug}/odds` for the whole card, `?include=odds` on the event or fight detail |
| How does the market think it ends (KO/TKO, submission, decision; total rounds; goes the distance)? | `props` on `GET /v1/fights/{id}/odds` (and on every bout of the card's odds) |
| How did the line move? | `GET /v1/fights/{id}/odds/history` (Pro and up) |
| What happened inside the fight: takedowns, knockdowns, referee stoppages, fouls? | `GET /v1/fights/{id}/timeline` — the official in-fight log of a settled UFC bout, with every confirmed foul (Pro and up) |
| Where was the fight fought, and who held control? | `GET /v1/fights/{id}/positions` — time at distance / clinch / ground, control by position, per round (Pro and up) |
| How often does this fighter commit fouls? Where do their fights happen? | `GET /v1/fighters/{id\|slug}/discipline` and `…/positions` (Pro and up) |
| Did X make weight? Who missed weight on a card? | `GET /v1/events/{id\|slug}/weigh-ins` (the whole card), `GET /v1/fights/{id}/weigh-ins` (one bout), `GET /v1/fighters/{id\|slug}/weigh-ins` (a fighter's history) — official weigh-ins on UFC cards: `weight_lbs`, `limit_lbs`, `missed_weight`, `over_by_lbs` (Hobby and up) |
| What kind of fighter is X — striker, wrestler, grappler? | `GET /v1/fighters/{id\|slug}/style` — the fighter style profile: `primary_style`, four percentile `scores` (striking, clinch, wrestling, submission), traits and the rates behind them (Hobby and up) |
| Is this fighter still on the UFC roster? | `roster` on `GET /v1/fighters/{id\|slug}` (`active`, `off_roster` = no longer listed, `retired`; as published by the promotion, every plan); `GET /v1/fighters?org=ufc&roster_status=active` lists them |
| Who signed with, left or retired from the UFC? | `GET /v1/rosters/ufc/moves` — confirmed roster moves, dated by the window they happened in (Pro and up) |
| Who is this fighter? | `GET /v1/fighters/{id\|slug}` and `…/history` |
| Who was ranked #1 in 2016? | `GET /v1/rankings/ufc?date=2016-11-14` (rank 0 = champion) |
| Where can I watch it in Germany? | `GET /v1/broadcast-rights/ufc?country=DE` |
| Tell me when the card changes | `POST /v1/webhook-endpoints` (Pro and up) |
| Push me every round as it happens | `POST /v1/webhook-endpoints` with `fight.started`, `round.started`, `round.ended`, `fight.ended` (UFC cards, unofficial until `fight.result`; Pro and up) |
| What is happening in the cage RIGHT NOW (round, clock, live stats)? | `GET /v1/events/{id\|slug}/live` (Pro and Business) — or the WebSocket below, which pushes every change |

Full list with every parameter: `references/endpoints.md`.

### Live fight night (Pro and Business)

On a UFC fight night (Contender Series included) one live document per card
holds the bout order and statuses, the bout in progress (phase, round, running
clock, unofficial in-fight stats, per-round splits, a timestamped action
timeline) and the last result. `GET /v1/events/{idOrSlug}/live` returns it once
(`data: null` when the card is not live). To stream it instead of polling:

1. Connect to `wss://live.ufcalendar.com/v1?key=<key>`.
2. Send `{"action":"subscribe","event":"<slug or id>"}`.
3. Read frames `{"type":"snapshot"|"update"|"fight.final"|"event.completed","data":<LiveState>}`;
   `{"action":"ping"}` answers `{"type":"pong","ts":…}`, a refusal arrives as
   `{"type":"error","code":…,"message":…}`.

A Pro key holds 2 sockets at once, a Business key 5; below Pro the REST call
answers `403 tier_required` and the socket upgrade is refused. The SDKs wrap it:
`live_stream()` (Python, `pip install 'ufcalendar[live]'`) and `subscribeLive()`
(TypeScript). In-fight numbers are **unofficial** — quote the settled result and
totals from `GET /v1/fights/{id}` and `/stats` once the bout is final.

### Webhooks, round by round (Pro and up)

`POST /v1/webhook-endpoints` registers a signed endpoint for any of twelve
event kinds: `event.announced`, `event.completed`, `fight.result`,
`card.changed`, `odds.moved`, `roster.changed`, `fight.stats_ready` (every
promotion, once per bout when a settled bout's statistics land) and the five
round-level kinds `event.started`, `fight.started`, `round.started`,
`round.ended`, `fight.ended`.

The round-level kinds fire on UFC cards (Contender Series included) and are
pushed within seconds of the official in-fight log. Every body carries
`occurred_at` and `unofficial: true`. `round.ended` carries the round's
unofficial stats per corner; `fight.ended` carries `unofficial_result` (the
winner and method as announced, or null when no call was logged within four minutes). The
official verdict is always `fight.result` — never report a round-level event
as the final result. Signature verification: `references/conventions.md`.

### Weigh-ins and style profiles (Hobby and up)

- **Weigh-ins** are the official results as published by the promotion, in
  pounds: UFC cards (Contender Series included) from 2000, near-complete from
  2006. `missed_weight` applies the one-pound allowance to a non-title bout and
  none to a title bout; it is null when the bout has no upper limit on record.
  `data: null` on the fight route means no weight is on record yet — not that
  the fighter missed. They appear once the promotion publishes them, which can
  be as late as the day of the card.
- **A style profile** is UFCalendar's own calculation from per-bout statistics:
  percentiles against every fighter in the same sport with 3+ bouts with
  statistics and 15+ minutes of fight time (`data: null` under that sample). It
  is not a promotion's rating, and it describes how a fighter has fought, not
  how good they are — never present a score as a ranking.
- Both need a Hobby, Pro or Business plan; the free plan gets
  `403 tier_required`.

## 4. Don'ts

- **Odds are information, never advice.** The API serves the UFCalendar
  consensus line only (current, opening, closing, movement; the series on Pro).
  Describe what the market priced; never tell anyone what to bet, never call a
  price "value", and never name a sportsbook (the API does not expose one).
- **Credit the images.** Fighter `images` are Wikimedia Commons / Creative
  Commons files. Every one carries `license`, `license_url` and `artist`, and
  displaying that credit is a licence requirement — not a style preference. If
  the surface you are building cannot show a credit, do not show the image.
- **Scorecards are the commission record only** — judge, per-round points, card
  totals, decision type, deductions. Media-member and fan scorecards are not
  part of the API; do not describe them as available.
- **Do not bulk-mirror the dataset.** Quotas are hard caps with no overage, and
  the per-minute limit is the real throttle. Cache what you fetch, page with
  the cursor, and respect `X-RateLimit-Remaining` and `Retry-After`.
- **Do not paginate blind.** A bare `/v1/events` is the upcoming calendar, not
  the archive (`status=upcoming` says the same thing explicitly); pass
  `status=completed` or `order=desc` for history.
- **On the free plan, budget the 100 requests a month (10 a minute).**
  `GET /v1/usage` shows `requests_used`, `requests_limit` and `reset_at`; the
  free budget is per account, shared by its key and its OAuth connections. A parameter an endpoint does not take is
  ignored and named in `meta.ignored_params` / `X-UFCalendar-Ignored-Params`;
  check it before trusting that a filter applied.
- **A recorded foul is not a ruling on intent.** The fight log and the
  discipline record report confirmed fouls in settled UFC bouts only. The log
  labels just two fouls, the eye poke and the low blow; any other foul (an
  illegal knee to a grounded opponent, an upkick, a headbutt, a bite, a fence
  grab) reaches it as a `generic` stoppage naming nobody, so it is reported
  only when a record confirms it. `basis` / `foul_basis` says which: `log`
  (the labelled row), `deduction` (the athletic commission took a point) or
  `result` (the bout ended on it: a disqualification or a "could not
  continue"). A `generic` stoppage with `is_foul: false` is not a foul; never
  count it as one. Stoppage reasons start on 8 December 2018; an earlier
  stoppage is unlabelled, never "no foul". Report the foul, its basis and the
  stoppage; do not call a fighter dirty on it. In position stats `null` means
  not tracked for that bout and `0` is a real zero.
- **Not affiliated** with, endorsed by or licensed by UFC, Zuffa, TKO or any
  promotion. The data is compiled from publicly accessible sources and is not an
  official or rights-cleared feed. Say so if it could be misread.

## 5. MCP vs REST vs SDK

- **MCP** (`https://api.ufcalendar.com/mcp`) — you are answering a question
  right now, inside an agent, and want tool calls instead of an HTTP client.
  62 tools; `get_plans`, `list_orgs` and `how_to_connect` need no credential
  and cost nothing. 1 tool call = 1 metered request. Setup per client:
  `references/mcp-clients.md`.
- **REST** — you are writing code in a language with no SDK, or you want the
  exact payload. `references/endpoints.md`.
- **SDK** — you are writing Python (`pip install ufcalendar`) or TypeScript
  (`npm install @ufcalendar/sdk`) and want pagination and errors handled.
  `references/sdk.md`.

### Which tool for which question

| Question | MCP tool |
|---|---|
| Who did X fight last? Their first UFC win? The most recent title fight? | `find_fights` — one call, not a walk through history |
| X vs Y — who has the edge, have they met? | `compare_fighters` |
| When is the next UFC card? What's next? | `get_next_event` (`include_card` for the bouts) |
| Who leads the division in wins? What are the all-time records? | `get_leaderboard` / `get_record_book` |
| What changed on this week's cards? | `list_changes` |
| Where can I watch it in my country? | `how_to_watch` (pass `country`) |
| Who should X fight next? Best matchups in a division? | `whos_next` / `get_matchmaker` |
| What are the odds on this bout / this card? | `get_fight_odds` / `get_event_odds` |
| How did the line move? | `get_odds_history` (Pro and up) |
| What is happening in the cage right now? | `get_event_live` (Pro and Business; the in-fight numbers are unofficial) |
| What happened inside the fight? Any fouls, point deductions or a disqualification? | `get_fight_timeline` (Pro and up) |
| Where was it fought — distance, clinch or ground — and who had control? | `get_fight_positions` / `get_fighter_positions` (Pro and up) |
| How often does X foul, or get fouled? | `get_fighter_discipline` (Pro and up) |
| Did X make weight? Who missed weight on a card? | `get_event_weigh_ins` (the whole card) / `get_fighter_weigh_ins` (a fighter's history) (Hobby and up) |
| What kind of fighter is X — striker, wrestler, grappler? | `get_fighter_style` (Hobby and up; UFCalendar's own percentiles, not a ranking) |
| Who is on the UFC roster? Who just left it? | `search_fighters` with `org: "ufc", roster_status` (every plan); `get_roster`, `get_roster_moves` (Pro and up) |
| Has UFCalendar written about it? | `search_articles` |

Rule of thumb: **answering** → MCP. **Building** → SDK, or REST if neither SDK
fits. Never scrape ufcalendar.com for data the API already serves.

## 6. References

- `references/endpoints.md` — every endpoint and parameter (generated from the
  OpenAPI document; it cannot drift).
- `references/conventions.md` — envelope, cursor pagination, errors, rate
  headers, tier gates, webhook signatures.
- `references/mcp-clients.md` — copy-paste config for Claude Code, Cursor,
  Codex, Claude.ai and ChatGPT.
- `references/sdk.md` — Python and TypeScript quickstarts.

Live sources of truth: <https://api.ufcalendar.com/llms.txt> (index),
<https://api.ufcalendar.com/llms-full.txt> (long-form),
<https://api.ufcalendar.com/openapi.json> (contract),
<https://api.ufcalendar.com/docs> (human docs),
<https://www.ufcalendar.com/developers/agents> (agent quickstart).
Support: api@ufcalendar.com — quote the `request_id` from the error body.
