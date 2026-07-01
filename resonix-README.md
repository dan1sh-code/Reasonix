<div align="center">

<img src="./docs/banner.svg" alt="Resonix banner" width="100%" />

<br />

<h3>Experience music beyond sound.</h3>

<p>
A modern, premium, AI-ready music streaming platform for desktop, web, tablet, and mobile.
</p>

<p>
  <img src="https://img.shields.io/badge/status-active--development-1DB954?style=flat-square" alt="status" />
  <img src="https://img.shields.io/badge/license-MIT-22E37A?style=flat-square" alt="license" />
  <img src="https://img.shields.io/badge/version-0.1.0-18181F?style=flat-square&labelColor=0B0B0F" alt="version" />
  <img src="https://img.shields.io/badge/platforms-web%20%7C%20desktop%20%7C%20tablet%20%7C%20mobile-0B0B0F?style=flat-square&labelColor=0B0B0F" alt="platforms" />
</p>

<p>
  <a href="#-features">Features</a> ·
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-getting-started">Getting started</a> ·
  <a href="./docs/API.md">API docs</a> ·
  <a href="./ROADMAP.md">Roadmap</a> ·
  <a href="./CONTRIBUTING.md">Contributing</a>
</p>

</div>

---

## About

**Resonix** combines *resonance* and *mix* — immersive sound, emotion, technology, and personalization in a single platform. It's built to feel like a real product from a music-tech startup: a considered design system, a service-oriented architecture, and documentation that lets a new contributor be productive on day one.

This repository is a **portfolio-quality reference implementation**. It demonstrates:

- A distinctive design system (not a Spotify/Apple Music/TIDAL reskin)
- A scalable, service-oriented architecture ready to grow into real infrastructure
- Production-grade repo hygiene: docs, changelog, roadmap, issue templates, CI-ready structure

## ✨ Features

| | |
|---|---|
| 🧠 **AI-curated discovery** | Recommendations shaped by listening context — time of day, activity, and mood — not just history. |
| 🎧 **Spatial audio engine** | Object-based mixing gives tracks real depth, auto-tuned to your output device. |
| 📱 **Seamless cross-device** | Queue, EQ, and playback position sync instantly across desktop, web, tablet, and mobile. |
| 📥 **True offline listening** | Full-quality downloads with no forced bitrate degradation or silent cache expiry. |
| 🎤 **Synced, styled lyrics** | Word-level lyric sync with typography that moves with the track's energy. |
| 🛋️ **Listening rooms** | Host a live, synced session with friends from any device. |

## 🖼 Screenshots

> Screenshots below are placeholders — replace with real captures once the client apps are wired up to the API.

| Home | Listening room | Now playing |
|---|---|---|
| ![Home screenshot placeholder](./docs/screenshots/home-placeholder.svg) | ![Listening room placeholder](./docs/screenshots/rooms-placeholder.svg) | ![Now playing placeholder](./docs/screenshots/player-placeholder.svg) |

The full marketing landing page lives at [`/apps/web-marketing/index.html`](./apps/web-marketing/index.html).

## 🏗 Architecture

<img src="./docs/architecture-diagram.svg" alt="Resonix architecture diagram" width="100%" />

Resonix is designed as a **service-oriented monorepo**: independently deployable services behind a single API gateway, sharing a common design system and API client across every front end. See [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) for the full write-up, including data flow, scaling notes, and technology rationale.

## 📁 Folder structure

```
resonix/
├── apps/
│   ├── web/                 # Primary web/desktop client (React + Vite)
│   ├── mobile/               # React Native client (iOS + Android)
│   └── web-marketing/        # Public landing page (this repo's index.html)
├── packages/
│   ├── ui/                   # Shared design system components
│   ├── api-client/           # Typed SDK for the Resonix API
│   └── config/                # Shared lint/build/tsconfig presets
├── services/
│   ├── catalog-service/       # Tracks, albums, artists, metadata
│   ├── streaming-service/     # Adaptive bitrate delivery
│   ├── recommendation-service/# AI-driven discovery engine
│   ├── social-service/        # Listening rooms, presence, realtime sync
│   └── identity-service/      # Auth, sessions, billing
├── docs/                      # Architecture, API docs, diagrams, screenshots
├── .github/                   # Issue templates, PR template, workflows
├── CHANGELOG.md
├── ROADMAP.md
├── CONTRIBUTING.md
└── LICENSE
```

Full breakdown with responsibilities per package: [`docs/FOLDER_STRUCTURE.md`](./docs/FOLDER_STRUCTURE.md).

## 🎨 Brand & design system

| Token | Value |
|---|---|
| Primary | `#1DB954` |
| Accent | `#22E37A` |
| Background | `#0B0B0F` |
| Surface | `#18181F` |
| Card | `#23232D` |
| Border | `#2E2E39` |
| Text primary | `#FFFFFF` |
| Text secondary | `#A8A8B3` |

Typography: **Inter** (body, medium weight) and **Poppins** (headings, bold). Full design language covers glassmorphism, frosted glass, soft shadows, rounded cards, skeleton loading, and micro-interactions — see [`docs/DESIGN_SYSTEM.md`](./docs/DESIGN_SYSTEM.md).

Logo assets (color + monochrome, SVG) are in [`assets/`](./assets).

## 🚀 Getting started

See the full [Installation Guide](./docs/INSTALLATION.md) for prerequisites and service-by-service setup. Quick start for the web client:

```bash
git clone https://github.com/resonix/resonix.git
cd resonix
npm install
npm run dev --workspace apps/web
```

The marketing landing page is a static file — open [`apps/web-marketing/index.html`](./apps/web-marketing/index.html) directly in a browser, or serve it with any static server.

## 📚 Documentation

- [Architecture](./docs/ARCHITECTURE.md)
- [API documentation](./docs/API.md)
- [Folder structure](./docs/FOLDER_STRUCTURE.md)
- [Design system](./docs/DESIGN_SYSTEM.md)
- [Installation guide](./docs/INSTALLATION.md)

## 🗺 Roadmap

High-level plan in [`ROADMAP.md`](./ROADMAP.md) — spatial audio v2, creator payouts, lossless tier, desktop app GA, and more.

## 🤝 Contributing

Contributions are welcome. Please read [`CONTRIBUTING.md`](./CONTRIBUTING.md) for coding standards, commit conventions, and the PR process before opening one.

## 📝 Changelog

Notable changes are tracked in [`CHANGELOG.md`](./CHANGELOG.md), following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 📄 License

Resonix is released under the [MIT License](./LICENSE).

---

<div align="center">
<sub>Built as a portfolio-quality reference project. Not affiliated with Spotify, Apple Music, TIDAL, or YouTube Music.</sub>
</div>
