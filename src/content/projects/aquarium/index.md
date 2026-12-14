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
cover: "./tv-aquarium.webp"
coverAlt: "The Aquarium TV screen: a turtle, an orange fish, a green fish, a pink jellyfish and other children's drawings swimming in an animated underwater scene."
screenshots:
  - image: "./phone-capture.webp"
    alt: "The phone app asking to adjust the corners of the sheet, with a photographed fish drawing on paper and four draggable corner handles."
    caption: "On the phone: photograph the paper and adjust its corners."
  - image: "./phone-preview.webp"
    alt: "The phone preview of the extracted fish drawing swimming in the aquarium, with options for kind and size and a Send to the TV button."
    caption: "Preview the extracted creature, pick its kind and size, then send it to the TV."
---

## Overview

The TV opens an anonymous aquarium and shows a join code and a QR code. A child draws a sea creature on paper, the phone app photographs it, and once the preview is confirmed the creature is sent to the TV, where it swims with the others. Free paper and printable templates both work, and the interface is available in Portuguese and English. The screenshots come from a local run, so the TV join code stays private.

## Engineering highlights

- Each drawing is extracted on the phone, without AI, and nothing leaves the device until the preview is confirmed.
- The backend is a Cloudflare Worker with SQLite-backed Durable Objects and a private R2 bucket, so it needs no VPS.
- Data is short-lived by design: an aquarium and its images are deleted when the TV ends it, or four hours after the TV disconnects.
- The TV client targets the older browser engine of webOS 4 televisions, and the build checks ES compatibility.
- Unit tests run with Vitest, including backend tests in the Workers runtime, and Playwright covers the phone app, the Worker and the TV screens. Tagged releases deploy automatically.

## Status

The TV screen in the browser, the phone app and the API are live. A packaged webOS app comes next, after a spike on real TV hardware.
