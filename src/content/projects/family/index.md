---
title: "Family Genealogy"
description: "A family-history website with an interactive ancestry tree, an event map and era views. The public view limits what it shows about living people; only an authenticated admin sees the full data."
date: 2026-12-01
tags:
  - Cloudflare Workers
  - Cloudflare Access
  - JavaScript
  - JWT
  - Privacy
demoUrl: "https://family.bwinkeler.com"
cover: "./fan-chart.webp"
coverAlt: "Fan chart of eight generations of ancestry drawn as colored rings by region of origin, with a legend of regions and counts on the right."
screenshots:
  - image: "./event-map.webp"
    alt: "Event map of the Atlantic with birthplaces in Brazil and Germany, counters for births, homes, emigration and deaths, and a time slider."
    caption: "The event map plots births, homes, emigration and deaths over time."
  - image: "./eras-timeline.webp"
    alt: "Timeline of regional eras from 1800 to 1990, drawn as bars colored from the parents' region to the children's region."
    caption: "Eras group the family by region and period."
---

## Overview

A genealogy project published as a website in Portuguese and English. Visitors can explore an interactive ancestry tree with generation views, a map of events, a fan chart organized by origin, a time-and-place view of each era and a document search. A restricted public projection limits what is shown about living people, and an authenticated admin area adds the full data and the archive viewer. The source repository is private, so there is no source link.

## Engineering highlights

- Privacy is enforced in the data, not only in the interface: the public projection limits what is shown about living people, and public narratives must pass a hash-based review. Changing a reviewed text returns it to restricted until it is reviewed again.
- Cloudflare Access protects the admin area, and the Worker independently validates the token signature, issuer, audience, claims and authorized email as defense in depth. It fails closed when anything is missing.
- Private assets are only served through the authenticated admin path, with `private, no-store` caching headers.
- Archive documents (images and PDFs) are never uploaded to the Worker or to object storage. The admin area links to them in a private repository and relies on the visitor's own session.
- Automated privacy and authentication tests run on the Node.js test runner, and a validation script checks the genealogy data, its sources and the privacy rules.

## Status

Deployed in December 2026 as a Cloudflare Worker serving static assets. It needs no database and no VPS.
