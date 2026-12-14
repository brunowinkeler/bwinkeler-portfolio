---
title: "Household Finances"
description: "A private finance platform for a two-person household: budgets, investments, goals and net worth, with reviewed statement imports and exact money handling."
date: 2026-11-11
tags:
  - TypeScript
  - React
  - Fastify
  - PostgreSQL
  - Drizzle ORM
  - Cloudflare Access
---

## Overview

A bilingual web app (Brazilian Portuguese and English) for tracking a household's money. It covers transactions, zero-based budgeting, reports, investments, goals, a simulator and net worth. Bank statements in common formats such as CAMT.053, MT940, CSV and PDF go through a review step before anything is saved, and an import can be undone. A privacy mode masks amounts on screen, and reports can be exported as JSON. The source repository is private and the app is restricted by Cloudflare Access, so there are no public links.

## Engineering highlights

- Money is stored as integer minor units with an explicit ISO 4217 currency. Conversions use the ECB rate for the booking date and round half-even, so totals stay exact.
- Two layers of access control: Cloudflare Access sits in front of the app, the API rejects requests that bypass it, and people then sign in to the app itself.
- A TypeScript monorepo with a Fastify API, a React and Vite front end and a shared package, using Drizzle ORM migrations on PostgreSQL.
- Separate runtime and migrator database roles, migrations that run before each rollout, and daily encrypted off-host backups.
- Statement files are parsed in memory and never stored as uploads.
- CI runs unit tests, Playwright end-to-end tests with axe accessibility checks, a dependency audit, secret scanning and Docker builds.
