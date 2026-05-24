# Quake Feed — Project Context

## What this is
A single-page web app that displays the last 24 hours of earthquakes worldwide on an interactive map, using the USGS public earthquake API. This is a learning project — the developer is new to Claude Code.

## Tech constraints (HARD RULES)
- **Single HTML file** with inline CSS and JS. No build step. No npm. No framework.
- **No API keys, no auth, no backend.**
- **One dependency only**: Leaflet (loaded via CDN) for the map.
- **Data source**: USGS GeoJSON feed — https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson
- Modern browsers only. No IE/legacy support.

## Code style
- Vanilla JS, ES6+. No jQuery, no React, no TypeScript.
- Keep functions small and named. No anonymous arrow chains.
- Comments only where the "why" isn't obvious from the code.

## Workflow rules for Claude
- **Always use Plan Mode for any change touching more than one section of the file.** Propose the plan, wait for approval.
- **Never add a dependency without asking.** If you think we need a library, propose it and explain why.
- **Never refactor unprompted.** If you see something you'd improve, mention it at the end of your response — don't change it.
- **Show diffs, not full file rewrites**, unless I ask for the full file.
- After making changes, suggest a git commit message in conventional commit format (e.g., `feat: add magnitude filter`).

## What "done" looks like for v1
- Map centered on world, zoomable
- All quakes from last 24h shown as circles, radius scaled by magnitude
- Color scale: green (M<2), yellow (2-4), orange (4-6), red (6+)
- Click a quake → popup with magnitude, location, time, depth, USGS link
- Small header with count of quakes and "last updated" timestamp
- Auto-refresh every 5 minutes
