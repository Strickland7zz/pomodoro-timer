# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Single-file Pomodoro timer (`pomodoro.html`) — no build step, no dependencies, no package manager. Open the file directly in a browser to run.

## How to test

Open `pomodoro.html` in a browser. No server or build tool required.

To speed up manual testing, open the browser console and set a shorter duration:
```js
settings.work = 1; settings.shortBreak = 0.2; settings.longBreak = 0.5;
state.remaining = settings.work * 60; state.total = state.remaining;
updateDisplay();
```

## Architecture

All code lives in one file, three layers:

| Layer | Purpose |
|-------|---------|
| HTML | Layout blocks: mode badge → SVG dial + stem/leaf → controls → stats dots → settings panel |
| CSS (`<style>`) | Skeuomorphic tomato dial with radial gradients, `stroke-dashoffset` progress ring, CSS custom properties for mode colors (`--color-work`, etc.) |
| JS (`<script>`, IIFE) | State machine with `idle → running → paused` states and `work → shortBreak → longBreak` modes |

### Key JS internals

- **State object** — single source of truth: `{ mode, status, remaining, total, completedToday, workCount }`
- **Timer** — `setInterval` at 200ms, but uses `Date.now()` delta for accuracy (survives browser background throttling)
- **Progress ring** — SVG circle with `stroke-dasharray` set to circumference (r=88), `stroke-dashoffset` driven by `remaining/total` fraction
- **Persistence** — `localStorage` with keys `pomodoro-settings` and `pomodoro-state`; cross-day detection via `toDateString()` comparison
- **Audio** — Web Audio API `AudioContext.createOscillator()` for chimes and ticks, no audio files
- **Notifications** — `Notification.requestPermission()` on first click, then `new Notification()` on session complete
- **Button UI** — `setButtonUI(status)` maps `{ idle: '开 始', running: '暂 停', paused: '继 续' }` and toggles `.pause` class
