---
title: "KeyPlay"
description: "A static, installable keyboard playground for toddlers: key presses draw big letters, symbols and emojis, pointer movement leaves colorful trails, and an adult stays in control."
date: 2026-08-15
tags:
  - TypeScript
  - Canvas 2D
  - Web Audio
  - PWA
  - Vite
  - Cloudflare Pages
repositoryUrl: "https://github.com/brunowinkeler/bwinkeler-keyplay"
demoUrl: "https://play.bwinkeler.com"
cover: "./play-rainbow.webp"
coverAlt: "KeyPlay in the Rainbow theme: large colorful letters and digits, emoji stars and balloons, and two pink trails painted on a deep violet stage."
screenshots:
  - image: "./parent-setup.webp"
    alt: "KeyPlay parent screen with a Start playing button, three themes (Rainbow, Space and Ocean), sound controls and the exit instructions."
    caption: "The parent screen: pick a theme and the sound, then start the session."
  - image: "./play-ocean.webp"
    alt: "KeyPlay in the Ocean theme: teal and blue letters, waves, a shell and bubbles with a green trail on a deep teal stage."
    caption: "The Ocean theme swaps the colors and the emoji."
---

## Overview

A toy for the youngest members of the family. Key presses draw large letters, digits and symbols, special keys such as Space or Backspace turn into emojis, and each press plays a short synthesized note. Mouse, pen and multitouch movement paints colorful trails, and a click or tap draws a themed emoji. Three themes (Rainbow, Space and Ocean) change the colors and emojis. An adult starts each session from a parent screen and can return to it at any time. The interface is in Brazilian Portuguese by default, with an English option.

## Engineering highlights

- Framework-free TypeScript on Canvas 2D, with Pointer Events and Web Audio. There is no backend, database or analytics.
- Fullscreen and Keyboard Lock are progressive enhancements: when a browser does not support them, or the user denies them, play simply continues in a window. Keys reserved by the operating system cannot be trapped, and the architecture notes document that limit.
- An installable PWA that precaches its assets and works offline after the first visit. Updates are offered from the parent screen, so a reload never interrupts a child mid-play.
- Losing focus pauses the session behind a resume prompt, from which the adult can resume or return to the parent screen.
- Vitest unit tests and Playwright end-to-end tests on desktop and mobile Chromium run in CI, and successful builds on `main` deploy to Cloudflare Pages.
