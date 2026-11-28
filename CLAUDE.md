# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

The public landing page for The Fairway Office, a luxury hosted golf travel company on the Costa del Sol. It is a static site served by a small Node server. The live site runs on Railway.

## Files

- `index.html`, `styles.css`, `script.js`: the page, its styles and its behaviour
- `assets/`: images and SVGs used by the page
- `FairwayOffice - HD 720p.mp4`: the hero video
- `server.js`: static file server with HTTP range support for the video
- `.claude/launch.json`: local preview configuration (port 3456)

## Working here

- Run locally with `node server.js`, then open http://localhost:3456
- There is no build step, linter or test suite
- Keep all copy and styling changes inside the three page files; do not add dependencies
- `.claude/settings.local.json` is personal and ignored by git
