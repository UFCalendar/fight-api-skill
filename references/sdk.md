# SDKs

Both clients wrap the same REST API: one method per endpoint, cursor pagination
handled for you, errors raised with the API's `code`, `message` and request id.

Both also wait out the per-minute limit on reads: a `GET` answered 429
`rate_limited` with `Retry-After` of 60 s or less sleeps that long (plus a little
jitter) and retries, up to `max_retries` / `maxRetries` times (default 3, `0`
disables). The monthly quota (`quota_exceeded`) and non-`GET` requests raise at
once. Python `ufcalendar` 0.8.4+, TypeScript `@ufcalendar/sdk` 0.8.5+.

## Python

```bash
pip install ufcalendar
```

```python
from ufcalendar import FightAPI

api = FightAPI("ufcalendar_...")          # or export UFCALENDAR_API_KEY=...

for ev in api.events(org="ufc", limit=5):        # upcoming, soonest first
    print(ev["starts_at"], ev["title"])

card = api.event("ufc-320")                       # full card + venue + broadcasts
rounds = api.fight_rounds(card["card"][0]["id"])  # round-by-round stats
cards = api.fight_scorecards(card["card"][0]["id"])  # the judges' cards
odds = api.fight_odds(card["card"][0]["id"])     # consensus line: current, opening, closing
board = api.rankings("ufc", date="2016-11-14")    # rank 0 = champion
history = api.fighter_history("islam-makhachev")  # multi-promotion career

plans = api.plans()                               # works without a key
```

Errors raise `FightAPIError` (`.status`, `.code`, `.message`, `.request_id`).
After every call `api.last_rate_limit` holds the `X-RateLimit-*` headers.

Live fight night (Pro and Business, 0.12.0+): `api.event_live("ufc-331")` returns
the live document of a UFC card (`None` when not live), and
`api.live_stream("ufc-331")` (`pip install 'ufcalendar[live]'`) yields every
frame off `wss://live.ufcalendar.com/v1`. In-fight numbers are unofficial.

Weigh-ins and style profiles (Hobby and up, 0.13.0+):
`api.event_weigh_ins("ufc-207-2016-12-30")`, `api.fight_weigh_ins(23411)`
(`None` when no weight is on record), `api.fighter_weigh_ins("johny-hendricks")`
and `api.fighter_style("islam-makhachev")` (`None` under 3 bouts with
statistics). `ufcalendar.WEBHOOK_EVENTS` lists every webhook kind, the
round-level ones included (Pro and up).

<https://pypi.org/project/ufcalendar/> · <https://github.com/UFCalendar/ufcalendar-python>

## TypeScript

```bash
npm install @ufcalendar/sdk
```

```ts
import { FightAPI } from '@ufcalendar/sdk';

const api = new FightAPI(process.env.UFCALENDAR_API_KEY);

for await (const ev of api.events({ org: 'ufc', limit: 5 })) {
  console.log(ev.starts_at, ev.title);
}

const card = await api.event('ufc-320');
const rounds = await api.fightRounds(card.card[0]!.id);
const cards = await api.fightScorecards(card.card[0]!.id);
const odds = await api.fightOdds(card.card[0]!.id);  // consensus line: current, opening, closing
const board = await api.rankings('ufc', { date: '2016-11-14' });
const history = await api.fighterHistory('islam-makhachev');

const plans = await api.plans();                  // works without a key
```

List methods are async generators; everything else returns the envelope's
`data`. Errors throw `FightAPIError` (`.status`, `.code`, `.message`,
`.requestId`); `api.lastMeta` and `api.lastRateLimit` hold the last response's
metadata. ESM + CJS, Node 18+, no runtime dependencies.

Live fight night (Pro and Business, 0.12.0+): `await api.eventLive('ufc-331')`
returns the live document of a UFC card (`null` when not live), and
`api.subscribeLive('ufc-331', onFrame, { until: 'final' })` calls `onFrame` with
every frame off `wss://live.ufcalendar.com/v1` and returns an unsubscribe
function (global `WebSocket` on Node 22+ and browsers; inject `ws` on older
Node). In-fight numbers are unofficial.

Weigh-ins and style profiles (Hobby and up, 0.13.0+):
`api.eventWeighIns('ufc-207-2016-12-30')`, `api.fightWeighIns(23411)` (`null`
when no weight is on record), `api.fighterWeighIns('johny-hendricks')` and
`api.fighterStyle('islam-makhachev')` (`null` under 3 bouts with statistics).
`WEBHOOK_EVENTS` lists every webhook kind, and `LiveWebhookEvent` types the
round-level bodies (Pro and up).

<https://www.npmjs.com/package/@ufcalendar/sdk> · <https://github.com/UFCalendar/ufcalendar-typescript>

## Neither language?

Generate a client from the OpenAPI 3.1 document at
<https://api.ufcalendar.com/openapi.json>, or call the REST endpoints directly —
see `endpoints.md` and `conventions.md`.
