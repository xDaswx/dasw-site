---
title: "Stumble Labs"
date: 2022-01-01
weight: 2
role: "Creator & maintainer"
period: "2022 – present"
status: "active"
tags: ["TypeScript", "Node.js", "PostgreSQL", "Redis", "RabbitMQ", "Angular", "Python", "Docker", "Prometheus", "Grafana"]
description: "Stumble Labs, a Stumble Guys stats and analytics platform: player tracking, ranked history, clans, leaderboards and a public API. By Dasw, since 2022."
summary: "A Stumble Guys stats and analytics platform: player tracking and stats history, clans, leaderboards, tournaments, a public API and Discord login."
slug: stumble-labs
---

**Creator & maintainer · 2022 – present** · [stumblelabs.net](https://stumblelabs.net/) · [GitHub](https://github.com/StumbleLabs)

Stumble Labs is a **stats and analytics platform for Stumble Guys** I created in 2022 and still maintain. Players look up any profile and follow how it changes over time, and developers, content creators and Discord bots use its data through a public API.

## What it does

- **Player profiles** with stats history, ranked history by season, titles and username history, and shareable profile cards
- **Clans** with member changes, season XP, missions and clan leaderboards
- **Global leaderboards**, tournament winners and a hall of fame
- **Game config changelog**: every change to the game's live configuration, versioned and browsable
- **Account verification** for Discord bots and community sites, so players can prove they own an account
- **Asset explorer**, a catalog of every map, and community translations
- **Public API** with API keys, per-key rate limits, documentation and client libraries in JavaScript and Python
- **Login with Discord** and public user profiles

## How it's built

- **API:** TypeScript and Express over **PostgreSQL**, which holds years of player history, with **Redis** caching, request validation, circuit breakers around upstream calls and per-key rate limiting
- **Data pipeline:** **RabbitMQ** queues feed consumers that record player history and leaderboards in the background, with a dead-letter queue for failed messages
- **Indexers:** players and clans are refreshed by activity tier, so active ones stay fresh while inactive ones are checked less often
- **Frontend:** Angular with prerendered pages for SEO, charts, and social cards generated on the server
- **Auth service:** Python (Flask) with Discord OAuth2 and MongoDB
- **Infrastructure:** Docker containers behind Traefik, Cloudflare in front, images built by GitHub Actions and rolled out automatically
- **Monitoring:** Prometheus metrics on every route, queue and cache, with Grafana dashboards for players online, indexing progress and API health

More on how the indexer works in [How Stumble Labs handles 42 million records without hammering the game's internal servers](/posts/how-stumble-labs-handles-millions-of-records/).

**Stack:** TypeScript · Node.js · Express · PostgreSQL · Redis · RabbitMQ · Angular · Python · Flask · MongoDB · Docker · Traefik · Cloudflare · GitHub Actions · Prometheus · Grafana

---

*Stumble Labs is a community project and is not endorsed by Scopely.*
