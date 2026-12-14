---
title: "Listly"
description: "A collaborative web app for task lists and simple lists that sync in real time across devices, shared by invitation and installable on the home screen."
date: 2026-07-30
tags:
  - TypeScript
  - React
  - Fastify
  - PostgreSQL
  - WebSockets
  - Docker
repositoryUrl: "https://github.com/brunowinkeler/bwinkeler-lists"
demoUrl: "https://lists.bwinkeler.com"
cover: "./lists-overview.webp"
coverAlt: "Listly overview: a form to create a list, two pinned lists and four more list tiles with task or simple badges and owner or editor roles."
screenshots:
  - image: "./task-list.webp"
    alt: "A task list called Weekend trip with a blue Planning category holding an open and a completed task, each with due date, assignee and notes."
    caption: "Task lists add color-coded categories, due dates, assignees and notes."
  - image: "./sharing-dark.webp"
    alt: "The dark theme showing a task above the Sharing panel, which lists one owner, two editors and a pending invitation."
    caption: "Sharing by invitation with Owner and Editor roles, here in the dark theme."
---

## Overview

Listly handles two kinds of lists: task lists, whose items have due dates, assignees and notes, and simple lists. Lists can be organized into categories, reordered by drag and drop, pinned, duplicated and shared by invitation with Owner or Editor roles. Changes reach every connected device over WebSockets, with automatic reconnection and a full resync, and in-app notifications cover invitations and task assignments. Accounts are by invitation, so the screenshots come from a local instance with sample data.

## Engineering highlights

- An npm-workspaces monorepo: a React and Vite single-page app, a Fastify API and shared Zod contracts that keep both sides in agreement.
- Accounts are invite-only, and sessions use opaque identifiers in Secure, HttpOnly cookies.
- The runtime and the migrations use different PostgreSQL roles, and schema changes ship as versioned migrations that run before each rollout.
- Real-time state is held in memory on a single backend replica and persisted in PostgreSQL, so no Redis or queue is needed. Ordering uses fractional indexes, which require PostgreSQL's binary `C` collation.
- CI runs formatting, linting, type checks, unit tests, database migration and seed, HTTP and WebSocket smoke tests, Playwright end-to-end tests and Docker image builds. Releases publish container images tagged with the semantic version and a `git-<sha>` tag.
