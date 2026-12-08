# Contributing to ROVENTIS TECHNOLOGIES (website)

This repository is the official website of Roventis Technologies. It is a
single-page static site — please keep it that way.

## How to contribute

1. Fork the repository and create a branch from `main`.
2. Keep changes small and focused; one concern per pull request.
3. Serve the site locally (`npm start`) and check the page in a browser
   before opening the pull request.
4. Describe what you changed and why in the pull request. Screenshots
   help for visual changes.

## Ground rules

- **Stay honest.** Do not invent clients, testimonials, metrics,
  services, or case studies. The testimonial block on the page is
  unattributed placeholder copy — do not present it as a real client.
- **Stay zero-dependency.** No frameworks, build tools, or npm
  dependencies without prior discussion with the maintainers.
- **Keep the structure.** One page (`index.html`), one stylesheet
  (`style.css`), one script (`app.js`), one static server (`server.js`).
- **Keep the design system.** Night theme, Sora + Geist Mono, cobalt /
  mint / violet accents. Match existing tokens in `style.css`.
- **Respect motion preferences.** New animations must honour
  `prefers-reduced-motion`, as the existing ones do.
- **Do not touch the duplicate folder.** `roventis-technologies/` inside
  the repo root is a known duplicate awaiting the owner's decision;
  leave it alone unless the owner asks otherwise.

## Questions

Open a GitHub issue, or email
[roventistechnologies@gmail.com](mailto:roventistechnologies@gmail.com).
