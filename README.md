# Plotline

Lay out a novel as scenes on a tension curve, track who is where, and find the sagging middle before your readers do.

**Live site:** https://vadym-rogynskyi.github.io/plotline-board/

![Screenshot of Plotline](cover.jpg)

## What it does

- Draggable scene cards that reshape the tension curve
- Three story structures to measure against
- Character threads that show who vanishes for too long
- Word count targets by act
- Outline export

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
