---
title: "Practice Companion"
description: "A local-first app for planning, running and reviewing piano and keyboard practice, with routines, a timer, a metronome and history, all stored on the device."
date: 2026-08-21
tags:
  - TypeScript
  - React
  - IndexedDB
  - Web Audio
  - PWA
  - Vite
repositoryUrl: "https://github.com/brunowinkeler/bwinkeler-music-practice"
demoUrl: "https://practice.bwinkeler.com"
---

## Overview

Musicians build activities and ordered routines, run timed sessions with pause and resume, step navigation and notes, then review their history and progress. A metronome offers tap tempo, several meters and visual beat cues, and a chord reference shows spellings and piano or guitar voicings offline. The interface is in Brazilian Portuguese by default, with English also available.

## Engineering highlights

- Local-first by design: practice data stays on the device in IndexedDB, through Dexie, and the app has no accounts, analytics or server-side practice data.
- Browsers can evict storage, so backup is the recovery path. A versioned JSON backup is validated before it atomically replaces the data, and history can also be exported as CSV.
- The metronome schedules clicks slightly ahead of time on the Web Audio clock to avoid timer jitter, with accuracy guaranteed only while the app is in the foreground.
- An installable, offline-capable PWA with keyboard operation, reduced-motion support and data tables for the charts.
- CI runs formatting, linting, type checks, unit tests, the build and artifact checks, plus Playwright end-to-end tests.
