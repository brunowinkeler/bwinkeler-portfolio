---
title: "Aquarium"
description: "Children's paper drawings come alive in an animated aquarium on the family TV. A phone app captures each drawing and a Cloudflare Worker delivers it to the TV in real time."
date: 2026-11-08
tags:
  - TypeScript
  - Cloudflare Workers
  - Durable Objects
  - React
  - PWA
  - webOS
repositoryUrl: "https://github.com/brunowinkeler/bwinkeler-aquarium"
demoUrl: "https://aquarium.bwinkeler.com"
---

## Overview

The TV opens an anonymous aquarium and shows a join code and a QR code. A child draws a sea creature on paper, the phone app photographs it, and once the preview is confirmed the creature is sent to the TV, where it swims with the others. Free paper and printable templates both work, and the interface is available in Portuguese and English.

## Engineering highlights

- Each drawing is extracted on the phone, without AI, and nothing leaves the device until the preview is confirmed.
- The backend is a Cloudflare Worker with SQLite-backed Durable Objects and a private R2 bucket, so it needs no VPS.
- Data is short-lived by design: an aquarium and its images are deleted when the TV ends it, or four hours after the TV disconnects.
- The TV client targets the older browser engine of webOS 4 televisions, and the build checks ES compatibility.
- Unit tests run with Vitest, including backend tests in the Workers runtime, and Playwright covers the phone app, the Worker and the TV screens. Tagged releases deploy automatically.

## Status

The TV screen in the browser, the phone app and the API are live. A packaged webOS app comes next, after a spike on real TV hardware.
