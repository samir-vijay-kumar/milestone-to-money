<!-- Author: Samir Vijay Kumar · © 2026 Samir Vijay Kumar. All rights reserved. -->
# Milestone to Money

On a big build, money moves down a chain, from the owner to the main contractor to the subcontractors and crews on site. Milestone to Money shows everyone where each milestone stands (done, verified, certified, paid) and lets a small subcontractor get paid on the day their work is certified.

**Unofficial concept.** Not affiliated with, or endorsed by, Deloitte. No Deloitte logos or brand assets are used. The interface takes cues from Deloitte's public visual language and uses the open Open Sans typeface. The companies, people and numbers in the prototype are fictional.

Concept, design and prototype by **Samir Vijay Kumar**.

## What's here

| Path | What it is |
|---|---|
| `showcase/` | The story page: `index.html`, `404.html`, `assets/` (screens, wireframes, resume) |
| `app/` | The working prototype, one self-contained HTML file |
| `.github/workflows/deploy.yml` | GitHub Pages deploy: the page at the site root, the prototype at `/app/` |

Plain HTML, CSS and JavaScript. No build step, no dependencies, no API keys.

## Preview locally

```sh
rm -rf _site && mkdir -p _site/app && cp -R showcase/. _site/ && cp -R app/. _site/app/ && python3 -m http.server 8765 --directory _site
```

Then open http://localhost:8765

## Prototype modes

- `app/`: full prototype. Desktop opens Kavita's owner view; screens 600px wide or less open Rakesh's phone app. The strip at the top switches between Kavita (owner), Priya (main contractor) and Rakesh (subcontractor) at every size.
- `app/?tour=1` to `?tour=6`: the six guided steps, with a Next button. The story page uses these on phones.
- `app/?embed=1`: no top strip, used inside the story page, which drives it through `postMessage` (same origin only).
- `app/?view=map|tie|ms|chg`: opens one of the owner's screens. `app/?device=epc` opens the contractor's desk.
- `app/?pview=work|done|hero|paid|chg`: opens a phone screen.

## Rights

© 2026 Samir Vijay Kumar. All rights reserved. No licence is granted to copy, modify or redistribute this work.
