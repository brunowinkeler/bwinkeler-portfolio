---
title: "Physics Lab"
description: "Interactive physics simulations in the browser: C++ compiled to WebAssembly, with HTML controls beside the canvas and typeset theory for each lab."
date: 2026-08-02
tags:
  - C++20
  - WebAssembly
  - Emscripten
  - Astro
  - TypeScript
  - Cloudflare Pages
repositoryUrl: "https://github.com/brunowinkeler/bwinkeler-physics"
demoUrl: "https://physics.bwinkeler.com"
cover: "./double-pendulum.webp"
coverAlt: "Pendulum Lab running a double pendulum, with colored trails drawn on the canvas and the HTML control panel on the right."
screenshots:
  - image: "./gas-brownian.webp"
    alt: "Gas and Brownian Motion lab showing about a thousand particles in a box and a pink tracer trail, next to the HTML controls."
    caption: "Brownian mode adds a heavier tracer inside a particle bath."
  - image: "./theory-page.webp"
    alt: "Pendulum theory page with the equation of motion and the damping term typeset with KaTeX, and an on-this-page outline."
    caption: "Every lab has a theory page rendered from the native project's own document."
---

## Overview

Physics Lab is a catalog of simulations, each paired with a theory page typeset with KaTeX. Three labs are published: ballistics, simple and double pendulums, and a 2D gas with Brownian motion. Each lab loads its own WebAssembly bundle, which runs the physics on the visitor's CPU and renders with WebGL.

## Engineering highlights

- The simulation code is the native [C++ physics core](/projects/cpp-physics-simulation/), pinned as a Git submodule at an exact revision. The web build compiles its production sources and leaves out the native entry point and application classes.
- Controls are plain HTML next to the canvas instead of an in-canvas interface, giving them native labels, focus order and keyboard support. Keyboard shortcuts are suspended while a control is being edited.
- The WebAssembly runtime is single-threaded and uses the browser's animation loop, with no Asyncify. Each lab is a separate bundle, and small screens skip the download.
- CI builds and tests the native code with CTest, runs the full web validation, Playwright smoke tests in Chromium and checks on the runtime assets.
