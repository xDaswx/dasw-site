---
title: "How Stumble Labs handles 42 million records without hammering the game's internal servers"
date: 2026-12-10
weight: 1
description: "How Stumble Labs handles 42 million records: demand-based tiers, adaptive backoff, a Postgres queue with SKIP LOCKED and RabbitMQ. By Dasw."
summary: "Demand-based tiers, adaptive backoff, a Postgres work queue with SKIP LOCKED, and RabbitMQ for history."
tags: ["PostgreSQL", "TypeScript", "RabbitMQ", "Node.js"]
slug: how-stumble-labs-handles-millions-of-records
---

[Stumble Labs](/projects/stumble-labs/) is a stats and analytics platform for Stumble Guys: you look up a player and see their trophies, ranked, titles, clan and how all of it changed over time. That history only exists if someone goes and fetches the profile again, and again, and again. Today that adds up to **over 42 million records** for almost 2 million players: profiles, stat snapshots, username and title changes, clan history.

That history isn't only for curious players. Much of the data we process also helps identify exploiters, and it feeds the analysis used to get hackers banned from Stumble Guys. For that, it has to be fresh and it has to be right.

The naive version is a cron job that refreshes every player every hour. It doesn't survive contact with reality. Most players in the database haven't been looked at in months, every refresh costs a request to the game's internal servers, and those requests should be spent where people are actually looking.

That last part isn't just good manners. This kind of traffic is monitored by the Stumble Guys API team, and the goal is to use as few of the game's resources as possible. Every design choice below comes back to that.

This post is about the indexer that decides **who gets refreshed and when**. Here's the whole picture before the details:

{{< mermaid >}}
flowchart TB
  U([Someone searches a player]) --> API[Stumble Labs API]
  I[Player indexer] -- "refresh, own key, no bump" --> API
  I -- "claim due batch (SKIP LOCKED)" --> S
  API -- "bump lastRequestedAt, enroll as hot" --> S[(Index state · Postgres)]
  API -- fetch profile --> G[Game's internal servers]
  API -- publish profile --> Q[[RabbitMQ · user-history-processing]]
  Q --> C[History consumer] --> H[(Player history · Postgres)]
{{< /mermaid >}}

## Let demand decide

The first idea is the one everything else builds on: a player's priority comes from **how recently someone looked them up on Stumble Labs**, not from how much they play. Every search bumps a `lastRequestedAt` timestamp, and every 30 minutes the indexer sorts players into four tiers:

| Tier | Looked up within | Refreshed every |
|---|---|---|
| hot | 2 hours | 15 min, backing off to 1 h |
| warm | 7 days | 1 h, backing off to 6 h |
| cold | 30 days | 12 h, backing off to 48 h |
| frozen | longer | only when someone searches again |

A player moves down a tier as time passes without lookups, and any new search sends them straight back to the top:

{{< mermaid >}}
stateDiagram-v2
  direction TB
  [*] --> hot: first search
  hot --> warm: no lookup for 2 h
  warm --> cold: no lookup for 7 days
  cold --> frozen: no lookup for 30 days
  warm --> hot: searched again
  cold --> hot: searched again
  frozen --> hot: searched again
{{< /mermaid >}}

A streamer pulling up their profile live gets refreshed every 15 minutes. Someone nobody has looked at since last season costs nothing.

Players join lazily. The first time anyone searches a player, they're enrolled as `hot` with a random delay of up to 15 minutes, so a burst of new searches doesn't turn into a burst of refreshes at the same second:

```sql
INSERT INTO stumbler_index_state ("userId", "tier", "nextCheckAt", "currentIntervalMs")
VALUES (:userId, 'hot', NOW() + (random() * INTERVAL '15 minutes'), 900000)
ON CONFLICT ("userId") DO NOTHING;
```

All of this state lives in its own table, `stumbler_index_state`, next to the main players table instead of inside it. The indexer can be dropped, rebuilt or reseeded without touching the data the site serves.

## Only count real changes

Inside a tier, the interval adapts. After each refresh the indexer hashes the fields that represent real progress (username, title, trophies, crowns, XP, ranked, skin, clan, created maps) and compares the hash with the last one:

- **changed:** reset to the tier's base interval;
- **unchanged:** double the interval, up to the tier's ceiling.

The field list is an explicit whitelist. Things like "is online right now" or cache flags change all the time without meaning anything, and if they were part of the hash every player would look busy forever.

Every interval also gets ±15% of random jitter. Without it, players enrolled at the same moment stay in lockstep forever and hit the game's servers in waves.

## A work queue in Postgres

The queue of "who's due" is just a Postgres table, and claiming work is a single statement:

```sql
WITH picked AS (
    SELECT "userId"
    FROM stumbler_index_state
    WHERE "nextCheckAt" <= NOW() AND "tier" <> 'frozen'
    ORDER BY CASE "tier" WHEN 'hot' THEN 0 WHEN 'warm' THEN 1 ELSE 2 END, "nextCheckAt"
    LIMIT 60
    FOR UPDATE SKIP LOCKED
)
UPDATE stumbler_index_state s
SET "nextCheckAt" = NOW() + INTERVAL '10 minutes'
FROM picked p
WHERE s."userId" = p."userId"
RETURNING s.*;
```

Two details do the heavy lifting:

- **`FOR UPDATE SKIP LOCKED`** lets several indexers run at once without ever picking the same player: rows another worker is claiming are simply skipped.
- **Pushing `nextCheckAt` 10 minutes ahead** works as a lease. If the process crashes halfway through a batch, those players aren't stuck: in 10 minutes they're due again and someone else picks them up.

A partial index on `nextCheckAt WHERE tier <> 'frozen'` keeps the claim cheap, because frozen players never enter the index.

## When things fail

Failures come in two kinds, and treating them the same way is a trap:

- **404, the player doesn't exist:** freeze them for good.
- **Anything else** (timeouts, 5xx, an outage): exponential backoff from 2 minutes up to 24 hours, with jitter, and **never freeze**.

The rule behind it: an outage on the other side must never remove players from the indexer permanently. When the game's servers come back, everyone who was failing gets picked up again, spread out by the jitter instead of all at once.

## Don't let the indexer feed itself

The indexer refreshes players by calling Stumble Labs' own search endpoint, the same path a user search takes, so the refreshed profile flows through exactly the same code. That creates a trap: if the indexer's requests bumped `lastRequestedAt` like a normal search, every player it refreshes would look "recently requested" and stay `hot` forever.

So the indexer uses its own API key, and that key is flagged to skip the bump. Only real people looking at a profile move it up a tier.

## Writing history without slowing anything down

Fetching a profile is fast; recording what changed is not. Username history, title history, stat snapshots and clan changes all have to be compared and written.

None of that happens in the request. The API publishes the fresh profile to a **RabbitMQ** queue, `user-history-processing`, as a persistent message, and a separate consumer container does the diffing and writing. The same queue receives profiles from user searches, clan syncs and batch jobs, each tagged with its source. The API stays fast, and if the consumer is down for a deploy, messages wait in the queue instead of being lost.

## Running it

The indexer runs as its own container next to the API. A few choices keep it boring to operate:

- **The tier reshuffle runs inside the loop** every 30 minutes, so there's no separate cron job to forget.
- **HTTP keep-alive** on the client, so refreshes don't pay a TCP and TLS handshake each time.
- **After 10 failed ticks in a row** (database down, broken connection pool) the process exits on purpose and the container is restarted clean, instead of looping forever in a broken state.

## Results

A snapshot from production while writing this post:

- The database holds **over 42 million records** (18 GB) for almost **2 million players**: 11 million ranked history entries, 9 million stat snapshots and 8.7 million clan snapshots, among others.
- Every day, about **680,000 player profiles are updated** across all pipelines (searches, clan syncs, leaderboards and the indexer), around **140,000 new history records** are stored, and RabbitMQ carries about **174,000 messages**.
- **31,344 players** are enrolled in the indexer: only players someone has searched since it launched in June 2026. Right now only **331 are hot**, and **21,196 (68%) are frozen**: they cost nothing until someone looks them up again.
- In the last 24 hours, **8,872 players** were refreshed, and **60% of them had actually changed**. The backoff keeps requests pointed at players who are moving.
- Based on the current intervals, the indexer makes **around 43,000 refreshes a day**. An hourly cron over the same players would make about 750,000: **roughly 94% fewer requests** to the game's servers. Hourly over all 2 million players, it would be 47 million a day.

## What I'd take away

- Spend refreshes where people are looking. Demand is a better priority signal than activity.
- Back off when nothing changes, and decide carefully what "changed" means.
- Postgres with `SKIP LOCKED` is a perfectly good work queue at this scale. No extra infrastructure needed.
- Tell permanent failures apart from temporary ones, and add jitter to anything that retries.
- Watch out for your own system feeding its signals back into itself.
