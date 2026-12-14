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
---

## Overview

A set of native desktop simulations written for learning and experimentation. Each module has its own theory document and an interactive Raylib and Dear ImGui front end:

- **Ballistics** with Runge-Kutta 4 and symplectic Euler integrators, launch states, history and trajectory recording.
- **Pendulums**, simple and double, with several integration methods, energy and phase-space plots and trail recording.
- **Gas and Brownian motion**, a 2D bath of particles with an optional tracer, elastic wall and particle collisions and a uniform grid for collision detection.

## Engineering highlights

- Physics, simulation, rendering, UI and tests all live in this repository. The browser adapter belongs to [Physics Lab](/projects/physics-lab/), which consumes this code as a pinned submodule.
- CMake presets drive the build, and FetchContent manages the dependencies: Raylib, Dear ImGui and GLM, plus GoogleTest for the tests.
- GoogleTest and GoogleMock domain tests are kept apart from graphical smoke tests, so the domain tests run without a display in CI while the graphical ones skip cleanly when none is available.
