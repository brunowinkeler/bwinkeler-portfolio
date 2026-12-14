---
title: "Platform Infrastructure"
description: "The shared foundation behind bwinkeler.com: one reverse proxy and one PostgreSQL instance for independently deployed apps, with encrypted backups and a written architecture contract."
date: 2026-07-28
tags:
  - Docker Compose
  - Caddy
  - PostgreSQL
  - Cloudflare
  - Bash
  - GitHub Actions
cover: "./architecture.webp"
coverAlt: "Architecture diagram: visitors reach Cloudflare, which serves the Pages and Workers apps directly and routes Listly and Household Finances through a shared Caddy proxy on a VPS to one PostgreSQL instance with encrypted off-host backups."
---

## Overview

Every application on bwinkeler.com lives in its own repository and ships independently. The infrastructure repository owns what they share, and the rules for using it: a Caddy reverse proxy, a PostgreSQL instance, the Docker networks, per-app database provisioning, encrypted backups, host bootstrap and disaster recovery. Its architecture document is the canonical contract: each application is expected to keep a copy of it, plus its own service manifest.

## Engineering highlights

- The contract assigns the public proxy, the shared database, the networks and the backups to this repository, not to the applications. Onboarding a VPS application follows a documented path: a service manifest, a Caddy route fragment and a provisioning run.
- An idempotent script creates each app's database and two roles: a runtime role for the service and a migrator role for schema changes.
- Daily PostgreSQL dumps are encrypted, checksummed and uploaded off the host, with daily, weekly and monthly retention. The restore script verifies the checksum and targets a scratch database by default, and a restore test has recovered the encrypted dumps into a scratch PostgreSQL instance.
- Safety rules are documented and scripted: pinned image versions instead of `latest`, no published database port, secrets kept out of Git, a read-only validation script and a deploy script that never removes volumes.
- CI runs ShellCheck, Caddy and Compose validation and actionlint. Decisions such as separate repositories instead of a submodule aggregator are recorded as ADRs.

## Applications on the platform

- **Containers on the VPS:** [Listly](/projects/listly/) and [Household Finances](/projects/finances/).
- **Cloudflare Pages:** [this portfolio](/projects/bwinkeler-platform/), [Physics Lab](/projects/physics-lab/), [KeyPlay](/projects/keyplay/) and [Practice Companion](/projects/practice-companion/).
- **Cloudflare Workers:** [Aquarium](/projects/aquarium/) and [Family Genealogy](/projects/family/).
