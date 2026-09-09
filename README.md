# CHIEF — Executive Operating System

Single-file front end (`index.html`) served by the existing CHIEF server. The API routes, `CHIEF_UI`
contract and business logic are unchanged from `index.pre-shell-redesign.html` (the pre-redesign backup).

## Master-shell architecture

The two supplied master renders are the visual product. The code lays live content into them.

| File | Role |
| --- | --- |
| `assets/chief-home-master.png` | HOME visual shell (city, cockpit, panel frames, metallic C, briefing frame, header) |
| `assets/chief-sales-master.png` | Universal module sub-screen shell (header, left rail, workspace, AI rail) |
| `assets/*.webp` | The supplied originals (1672×941) the PNGs were upscaled from |
| `assets/fonts/` | Self-hosted Rajdhani / Inter so the TV never falls back to a system face |

Everything renders on a fixed 1920×1080 stage (`#chiefStage`) that is scaled as one unit to the real
display (1080p, 1440p, 4K, letterboxed otherwise). Live panels are inset masks placed over the render's
sample content; the rendered frames, glass, city and C are never redrawn.

## Keys

| Key | Action |
| --- | --- |
| ← → ↑ ↓ | move the selection across the 12 home panels (nav sections inside a module) |
| Enter | open the selected module |
| Esc | back to CHIEF / close briefing / leave CEO mode |
| B | executive briefing · C | CEO mode · R | reset |
| F9 / F10 | dev comparison overlays (home / sales master at 35 %, press again for difference mode) |

`?sample=1` on the URL holds the built-in sample data and disables the live refresh — for visual
comparison against the masters only.
