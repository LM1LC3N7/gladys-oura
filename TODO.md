# TODO — Oura v1

Handoff document: what is done, what was decided, what comes next. Keep it
up to date at the end of every milestone.

## Working method

- One milestone at a time, one commit per milestone, tests green before moving on.
- After each milestone: `npm run format:check`, `npm run lint`, `npm test`
  (Node 22 and 24), `npm run audit`, `npx github:GladysAssistant/integration-store .`,
  then update README, `docs/en.md`, `docs/fr.md`, `CHANGELOG.md` and this file.
- No forum topic of its own, no forum post from a module session: the batch
  reserved in /t/10385 (lot 12) gets one recap message there.
- The `gladys-assistant-integration` topic is added at the first real release only.

## Status

- [x] **Milestone 1 — core** (2026-10-21): OAuth2 of the user's Oura app
      (Connect returning to Gladys, or a pasted address; the Gladys return
      address shown in the status while not connected; a state serving once),
      tokens in `/data` renewed by a timer (single flight, a minute floor kept
      in `/data`), six collections read per cycle (daily_sleep primary; the
      others secondary), one read-only device of 13 features, persisted stops
      and pauses (429, 5xx, 403, daily budget, errors), never a read sooner
      than the interval, badge, docs en/fr with the Oura app step by step,
      cover. Tested against made-up answers only (Node 22 and 24). The store
      validator cannot run from the development sandbox: it runs at
      publication. No Docker on this PC: the image was not built here (the CI
      builds it).
- [x] **Fixes of review 1** (2026-10-21): each record published once (no
      heartbeat, `created_at` of the heart rate sample, nothing after a
      failure), scope `spo2`, `moi` token endpoint by default and kept in the
      session, a renewal answer kept unless the session was replaced, no
      device before an authorization, an exact message after a sign-in, the
      OAuth ack without waiting for Discovery, heart rate pages kept, badge at
      a restart, 403 text, docs.
- [x] **Tokens out of `/data`** (2026-11-19, patch): rule "no secret in
      `/data`". The session is saved by `setConfig({ session })` (key outside
      the config_schema, never sent to the front), as gladys-meeting-status.
      Tests: migration, refused setConfig, restart, no token in /data, logs
      nor statuses; mutants killed.
- [ ] **Milestone 2 — real account**: run against a real account and ring
      (see "To check on a real account"), turn the answers (anonymized) into
      fixtures, fix what differs.
- [ ] **Later**: ring battery (`ring_configuration` scope), stress and
      resilience (`stress` scope), workouts, scene triggers (sleep score
      below a threshold, ring synced) if users ask.

## Decisions

- Logo/trademark (2026-12-08): logo NOT used: https://ouraring.com/intellectual-property-notice and the footer of https://ouraring.com/ say the Oura trademarks may not be used or reproduced without permission; Oura Health Oy read in the footer and that notice.

- **Version 0.1.0 set by hand** in `package.json`, `package-lock.json`, the
  manifest and `docker_image` (`ghcr.io/lm1lc3n7/gladys-oura:0.1.0`); the
  first patch release gives 0.1.1.
- **References**: oura-ring 1.0.1 (MIT, hedgertronic) for the OAuth2 flow and
  louispires/Oura-Home-Assistant-Integration (MIT) for the collections and the
  choice of the records; both licenses read in their `LICENSE` file, notices
  in `THIRD_PARTY_NOTICES.md`, copied into the image. Neighbour modules
  followed: gladys-sungrow (OAuth2 model, approved), gladys-dexcom (health:
  no history, not a medical device, nothing in the logs).
- **OAuth2 only**: Oura no longer accepts personal access tokens. The user
  creates the app (no shared client secret in the image). Same model as
  gladys-sungrow: Connect with Gladys' return, or a redirect URI of the user
  and a pasted address; state of 128 random bits, 15 minutes, one use.
- **Token endpoint chosen by the user, `moi` by default** (review 1). The
  Home Assistant integration (const.py lines 29-33, application_credentials.py,
  release notes, issue #75) says `moi.ouraring.com/oauth/v2/ext/oauth-token` is
  the live endpoint for the apps of the legacy and of the current portal, and
  `api.ouraring.com/oauth/token` is kept only for the few legacy apps `moi`
  refuses; `api` refuses the codes of current apps and the refusal consumes
  the code. `api` stays as an option: the OpenAPI specification 1.41 and
  oura-ring still name it. Never both one after the other. A session keeps the
  endpoint that issued it (in the session kept by Gladys) and is renewed there; a new choice
  applies at the next Connect.
- **Scopes `daily heartrate spo2`** only (names of the OpenAPI specification
  1.41; `spo2Daily` was the name up to 1.37, the HA integration moved to
  `spo2`): no `email`, no `personal`
  (age, weight, sex). So no Oura account id is read: the device id is a hash
  of the client id (one Oura account per app).
- **Primary / secondary collections**: `daily_sleep` decides the cycle (a 401
  there renews once then stops; 403 a 6-hour pause: the membership). The
  others (readiness, activity, sleep periods, SpO2, heart rate) are left out
  alone on 401/403 (scope not granted, ring or membership without the
  feature), 5xx, timeout or network error; a 401 there never renews. A 429
  anywhere pauses everything.
- **Interval** 30 minutes by default, 15 minimum: the ring syncs through the
  phone app. Daily budget 1,000 requests (8 per cycle at most). Oura allows
  5,000 requests per 5 minutes.
- **Freshness**: daily records of yesterday or today (UTC, with tomorrow for
  timezones ahead), heart rate samples of the last 3 hours; anything older is
  not published as current. The sleep shown is the main sleep (`long_sleep`)
  of the latest day, otherwise its longest completed period.
- **Features without a core unit** (scores, bpm, ms, %, °C deviation) are
  `unknown` sensors, the unit in the name; the deviation of body temperature
  is never a `temperature-sensor` (room temperature scenes). Durations are
  `duration` in hours. `keep_history: false` for all (health data).
- **Each record published once** (review 1): a reading carries a key (value@day,
  bpm@timestamp, as gladys-dexcom) and an end of currency (two days after its
  day, 3 hours after a heart rate sample); no heartbeat, nothing queued after
  a failed read, `publishStates` with `created_at` = the sample time for the
  heart rate; a device created again gets only the readings still current.
  A heart rate older than the last one sent is never sent.
- **A dated heart rate does not trigger scenes** (review 2): with `created_at`
  the core goes through `saveHistoricalState`, which emits no
  `TRIGGERS.CHECK` (unlike `saveState`). Kept on purpose: the exact time of
  the sample matters more than a scene on a value that may be hours late.
  Said in the docs. The keys are set as sent before the request (the
  previous one put back on a failure), and a reading equal to what was sent
  drops an older one still waiting (review 2).
- **Heart rate pages**: oldest first, three at most, `fields=timestamp,bpm`;
  a failing page keeps those already read (the sample keeps its own time).
- **Tokens in Gladys, never in `/data`** (rule of the brief): saved by
  `setConfig({ session })` (key outside the schema, never sent to the front),
  read once at the first start (afterwards the process holds the truth);
  writes go one at a time through a queue (each sends the session of the
  moment). A renewal is sent only while `gladys.connected` and right after a
  witness write of the current session succeeded (else nothing sent, retried
  in 1 min, not counted as a failure); the renewed token is saved before it is
  used; a failed save is retried by a timer (10 s, 10 s, 10 s, 30 s, then
  every minute), at each reconnection and before each read, and blocks any
  other renewal (review r1). A refused witness write waits a minute (no
  loop). `stop()` leaves no session timer (a write in flight that fails after
  it arms nothing); `shutdown()` (index.js) waits for a renewal in flight and
  the session writes, 8 s at most, then nothing runs (review r2); a renewal
  asked while stopping (a 401 on a read in flight) never leaves (review r3). Tokens of an older `/data` (`session`) are moved to Gladys at
  start when Gladys holds none (never over a session of Gladys), then
  removed; refused, they stay in `/data` (`legacySession`) and still serve.
  Known limit, exactly: Gladys accepts the witness write, Oura renews, Gladys
  refuses the new token (fraction of a second later), and the container
  restarts before a retry succeeds: the new token is lost, **Session ended**.
- **The OAuth return is acked once the session save in Gladys was tried**; Discovery,
  status and the read follow without being waited for (Gladys cuts at 5 s).
  "Test Oura" has 120 s: 9 requests of 8 s at most.
- **A renewal answer is dropped only when the session was replaced** (a new
  authorization, another client); a restart waits for a renewal in flight,
  and the file store reads after the pending writes (review 1).
- **No health value in `/data`**: after a restart, nothing is published until
  the next read (the status still says connected when the last read
  succeeded).
- **After a sign-in**, the read waits the interval if a read ran less than the
  interval ago (never sooner, whatever starts it).
- **Test button after an access refused**: lifts the stop for one read, still
  never sooner than the interval.
- **No scene trigger** in v1 (`publishSceneEvent` not used).

## To check on a real account

- The developer portal: the names of the pages and fields, whether it asks
  for scopes, whether a redirect URI must be https (and whether
  `http://localhost` is accepted), whether several redirect URIs are allowed.
- The authorization: that the scope `spo2` is accepted; that `state` comes
  back; that `moi` works for a new app (and whether `moi` renews a session
  issued by `api`); the token answer
  (`expires_in`, a new `refresh_token` at each renewal).
- The answers: the fields read (`score`, `temperature_deviation`, `steps`,
  `active_calories`, `total_sleep_duration`, `deep_sleep_duration`,
  `rem_sleep_duration`, `lowest_heart_rate`, `average_hrv`,
  `spo2_percentage.average`, `bpm`, `timestamp`), the `day` of a record
  around midnight in Europe, whether `end_date` is inclusive, the size of a
  `sleep` answer of three days.
- The status codes: 401 on a scope not granted, 403 without membership, 429
  with or without `Retry-After`.
- [ ] r3 mineurs : tester le câblage de index.js (R9) ; borner le test d'arrêt pour qu'il échoue avant les 60 s du lanceur.
