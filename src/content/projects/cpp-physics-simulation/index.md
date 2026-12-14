---
title: "C++ Physics Simulation"
description: "The native C++20 core behind Physics Lab: ballistics, pendulums and a 2D gas with Brownian motion, with selectable numerical integrators and domain tests."
date: 2026-03-14
tags:
  - C++20
  - CMake
  - Raylib
  - Dear ImGui
  - GoogleTest
repositoryUrl: "https://github.com/brunowinkeler/cpp-physics-simulation"
cover: "../physics-lab/ballistics.webp"
coverAlt: "The ballistics simulation running in the browser: a parabolic trajectory with apex and range markers above the ground line, and launch parameters on the right."
screenshots:
  - image: "../physics-lab/double-pendulum.webp"
    alt: "The double pendulum simulation running in the browser, with colored trails on the canvas and the control panel on the right."
    caption: "The same C++ core running in the browser as WebAssembly, in Physics Lab."
  - image: "../physics-lab/gas-brownian.webp"
    alt: "The gas and Brownian motion simulation running in the browser, with a particle bath and a pink tracer trail."
    caption: "The Brownian motion module, again through the web build."
---

## Overview

A set of native desktop simulations written for learning and experimentation. Each module has its own theory document and an interactive Raylib and Dear ImGui front end:

- **Ballistics** with Runge-Kutta 4 and symplectic Euler integrators, launch states, history and trajectory recording.
- **Pendulums**, simple and double, with several integration methods, energy and phase-space plots and trail recording.
- **Gas and Brownian motion**, a 2D bath of particles with an optional tracer, elastic wall and particle collisions and a uniform grid for collision detection.

The screenshots show this same code running in the browser through WebAssembly in [Physics Lab](/projects/physics-lab/). The native applications draw their panels with Dear ImGui instead of HTML controls.

## Engineering highlights

- Physics, simulation, rendering, UI and tests all live in this repository. The browser adapter belongs to [Physics Lab](/projects/physics-lab/), which consumes this code as a pinned submodule.
- CMake presets drive the build, and FetchContent manages the dependencies: Raylib, Dear ImGui and GLM, plus GoogleTest for the tests.
- GoogleTest and GoogleMock domain tests are kept apart from graphical smoke tests, so the domain tests run without a display in CI while the graphical ones skip cleanly when none is available.
