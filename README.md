<div align="center">

# ROVENTIS TECHNOLOGIES

**WE ENGINEER HIGH-PERFORMANCE SOFTWARE, CUSTOM WEB SYSTEMS, AND AUTONOMOUS AI FOR AMBITIOUS ENTERPRISES.**

The official website of Roventis Technologies — a single-page company site
built with pure HTML5, CSS3, and vanilla ES6+, with interactive 3D demos
and a meeting-transcript design. No framework, no build step, no backend.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](index.html)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](style.css)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)](app.js)
[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D18-339933?logo=node.js&logoColor=white)](server.js)
[![Render](https://img.shields.io/badge/Render-Static_Site-46E3B7?logo=render&logoColor=black)](render.yaml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[![CI](https://github.com/roventis/roventis-technologies/actions/workflows/ci.yml/badge.svg)](https://github.com/roventis/roventis-technologies/actions/workflows/ci.yml)

*Built by [Roventis Technologies](https://github.com/roventis) · India ·
Global remote delivery · [roventistechnologies@gmail.com](mailto:roventistechnologies@gmail.com)*

</div>

---

## Contents

1. [About](#about)
2. [What the Site Contains](#what-the-site-contains)
3. [Interactive Demos](#interactive-demos)
4. [Technology Stack](#technology-stack)
5. [Design System](#design-system)
6. [Local Development](#local-development)
7. [Deployment](#deployment)
8. [Project Structure](#project-structure)
9. [Known Limitations](#known-limitations)
10. [Contributing](#contributing)
11. [License](#license)

---

## About

This repository is the official web platform for **Roventis Technologies**,
a software engineering company based in India. The site presents the
company's services — custom web applications, e-commerce and payment
systems, mobile apps, AI chatbots and agents, and business automation —
as a single scrolling page styled as an engineering meeting being
transcribed: chapters with timestamps, a live recording clock, a speaker
card, and a 3D application window.

The site is a **static marketing page**. The "live" panels on it —
transcript streams, telemetry bars, metric counters, the event log — are
scripted front-end demos whose content is baked into the page and
animated by `app.js`. There is no backend, API, database, or live data
feed in this repository. Nothing on the page is connected to a real
production system.

## What the Site Contains

The page is one `index.html` document with eleven sections:

| # | Section | Content |
|---|---------|---------|
| 1 | Hero | Word-by-word transcript headline, speaker card with a quote log, and a 3D app window showing a system dashboard preview (throughput, latency, integrations, AI queue, event stream) |
| 2 | Live Application Engine | Four interactive demo tiles (see below) |
| 3 | Engineering Lifecycle | Three process steps beside a pinned cockpit screen that swaps views per step (architecture blueprint, code + build pipeline, deployment cockpit) |
| 4 | Proof | A client quote block and four animated stat counters |
| 5 | Integrations & Ecosystem | One long sentence of tool names (payments, messaging, databases, cloud, AI models, automation, front-end, mobile), hoverable by category |
| 6 | Zero-Trust Security | Four privacy promises beside an interactive data-redaction sandbox |
| 7 | Scope & Pricing | Three tiers (MVP Sprint, Full-Scale SaaS & Automation, Enterprise Custom Architecture), all custom-quote only — no fixed prices — plus a project/retainer toggle and an interactive scope estimator |
| 8 | FAQ | Five questions in a single-open accordion |
| 9 | Contact | Direct contact details and a project inquiry form |
| 10 | Closing | "Every great system begins as a conversation." |
| 11 | Footer | Company summary, capability and navigation links, contact details, giant brand name |

The service claims on the page (uptime, latency, test coverage, delivery
timelines, integration support) are the company's own marketing copy as
presented on the site. The testimonial in the Proof section is an
unattributed, placeholder-style quote — no client is named anywhere in
this repository, and none should be read into it.

## Interactive Demos

All interactions are vanilla JavaScript in `app.js`, with
`prefers-reduced-motion` respected for the 3D window, spotlight, and
counters.

- **Recording clock** — starts at `00:01:24`, ticks every second, and
  advances by up to 34 minutes as you scroll to the bottom of the page.
- **3D app window** — lies back at `rotateX(22deg)` and sits upright
  (`rotateX(0deg)`, scale 0.94 → 1) as it scrolls into view.
- **Spotlight grid** — a soft glow follows the cursor over the four demo
  tiles; tiles tilt up to ±4° toward the cursor and the glow drifts with
  scroll when the mouse is elsewhere.
- **Live transcript tile** — appends four canned transcript lines on a
  4.5-second interval, keeping at most five visible.
- **Action-items tile** — "Re-run Pipeline" replays the checklist:
  tasks 3 and 4 move from pending/building/scanning to done/passed over
  about two seconds, and the counter moves from 2 of 4 to 4 of 4.
- **AI query tile** — clickable timestamp links show a "seeking to
  timecode" notice for ~3 seconds. There is no media playback; the seek
  is a visual demo.
- **Pinned cockpit** — clicking a process step, or scrolling past it,
  swaps the cockpit view, title, and footer text (blueprint → code and
  build → deployment).
- **Stat counters** — animate once to their targets (99.98% uptime,
  120 ms latency, 100% coverage, 24/7 monitoring) over 1.8 seconds when
  scrolled into view.
- **Redaction sandbox** — toggles four masked demo strings between
  `[REDACTED_…]` placeholders and revealed text. The revealed strings
  are clearly fabricated placeholders, not real credentials.
- **Pricing toggle** — switches the three tiers between fixed-scope
  project sprints and dedicated engineering retainer wording.
- **Scope estimator** — six capability checkboxes map to a sprint
  estimate (2–3, 4–6, or 7–10 weeks by count); "Lock Scope" pre-fills
  the contact form's description field with the selection.
- **FAQ accordion** — one open answer at a time.
- **Inquiry form** — validates name, business email, and project
  details in the browser and shows an in-page success card. It does
  **not** submit anywhere: there is no `fetch`/XHR call in `app.js` and
  no backend endpoint. The success card's "logged to
  roventistechnologies@gmail.com" line is display copy only. Real
  contact is the `mailto:` link.

## Technology Stack

| Layer | Choice |
|---|---|
| Markup | HTML5, single `index.html` (1,439 lines), semantic sections |
| Styling | CSS3, custom properties, Grid, 3D perspective transforms, responsive breakpoints at 1024 px and 768 px |
| Behaviour | Vanilla ES6+ JavaScript (`app.js`), no framework, no dependencies, no build step |
| Typography | Sora (headlines) and Geist Mono (labels, timestamps, numbers), loaded from Google Fonts |
| Local / fallback server | Zero-dependency Node.js static server (`server.js`, Node ≥ 18) |
| Hosting | Render static site (`render.yaml`), SPA rewrite of all routes to `/index.html` |

## Design System

- **Theme:** dark "night" — Night `#0B0D10`, Panel `#14181D`, Soft White
  `#E8ECEF`, Cobalt `#1754EE`, Mint `#6EF2C6`, Violet `#9C8CFF`.
- **Texture:** fixed ruled-notebook-lines and film-grain overlays.
- **Layout:** 1280 px max container, fluid padding via `clamp()`.
- **Motion:** eased transitions (`cubic-bezier(0.16, 1, 0.3, 1)`),
  blur-to-sharp word reveal, scroll-driven 3D transforms; all calmed
  under `prefers-reduced-motion`.

## Local Development

Prerequisites: Node.js 18 or later. There are no npm dependencies.

```bash
git clone https://github.com/roventis/roventis-technologies.git
cd roventis-technologies
npm install   # no dependencies; safe to skip
npm start     # runs `node server.js`, serves the site on http://localhost:3000
```

`server.js` is a zero-dependency static file server: it serves
`index.html` for `/`, maps extensions to MIME types, and falls back to
`index.html` for unknown paths (matching the Render SPA rewrite). Set
`PORT` to change the port.

```bash
npm run build   # placeholder by design: prints "Build successful" (Render needs no build)
```

> The page loads Sora and Geist Mono from Google Fonts, so the intended
> typography needs internet access. Everything else works offline.

## Deployment

Deployment is pre-configured for Render via `render.yaml`:

- **Platform:** Render Static Site
- **Build Command:** *(leave empty)*
- **Publish Directory:** `.`
- **Routing:** every path rewrites to `/index.html`

Pushing to `main` is enough for Render to pick up the change once the
static site is connected to this repository in the Render dashboard.

## Project Structure

```text
roventis-technologies/
├── index.html                  # The entire site: 11 sections, one page
├── style.css                   # Design system + all component styles
├── app.js                      # All interactions (see Interactive Demos)
├── server.js                   # Zero-dependency Node static server (local use)
├── package.json                # start/build scripts, Node >= 18, MIT
├── render.yaml                 # Render static-site blueprint
├── README.md                   # This file
├── LICENSE                     # MIT
├── CONTRIBUTING.md
├── SECURITY.md
├── SUPPORT.md
├── .github/
│   └── workflows/
│       └── ci.yml              # Static checks: syntax, metadata, HTML sanity
└── roventis-technologies/      # ⚠️ Duplicate copy of the 5 app files (see below)
    ├── index.html
    ├── style.css
    ├── app.js
    ├── server.js
    └── package.json
```

> **Duplicate folder:** `roventis-technologies/` inside the repo root
> contains a second copy of the same five application files. It looks
> like an accidental double-commit, not an intentional structure. It is
> left untouched here pending the owner's decision — see
> [Known Limitations](#known-limitations).

## Known Limitations

- **No backend.** The inquiry form does not send data anywhere; use the
  published email address to contact the company.
- **Demo content, not live data.** Transcript lines, telemetry values,
  counters, and the event stream are fixed page content animated by
  JavaScript. They do not reflect any real system.
- **No named clients.** The testimonial is unattributed placeholder
  copy. Do not present it as a real client endorsement.
- **No tests, lint, or build.** The CI workflow validates file syntax,
  package metadata, and basic HTML sanity only. It does not render the
  page or test it in a browser.
- **No screenshots in this README yet.** None were captured for this
  revision.
- **Duplicate nested folder.** `roventis-technologies/` duplicates the
  five app files; it is flagged for the owner to remove or keep.
- **Fonts need the network.** Sora and Geist Mono come from Google
  Fonts; offline the page falls back to system fonts.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). This is the company's official
website: keep changes honest (no invented clients, metrics, or
services), keep the zero-dependency single-page structure, and verify
by serving the site locally before opening a pull request.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Roventis Technologies.

## Live Site

Visit the live company website at [roventis.dpdns.org](https://roventis.dpdns.org).



## Support and Contributing

- For help or questions, see [SUPPORT.md](SUPPORT.md) or email roventistechnologies@gmail.com.
- To contribute, please read [CONTRIBUTING.md](CONTRIBUTING.md) first.
- Security issues should be reported as described in [SECURITY.md](SECURITY.md).


## Related Projects

- [ROVENTIS RETAIL](https://github.com/roventis/roventis-retail) — offline-first desktop POS and retail management
- [Demo E-Commerce Store](https://github.com/roventis/demo-ecommerce-store) — full-stack B2C e-commerce demo for India
- [Misty Valley Resort](https://github.com/roventis/misty-valley-resort) — resort and events website
- [Suma Ravi Convention Hall](https://github.com/roventis/suma-ravi-convention-hall) — convention hall website
