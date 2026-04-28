# banner-design-pro — Case Study

A single-page case study for the [`banner-design-pro`](https://github.com/sauravg666/banner-design-pro) Claude Code skill — the skill that turns a single command into multi-format, art-directed banners.

**Live demo:** https://sauravg666.github.io/banner-design-pro-casestudy/

## What's inside

- Hero with a 5-banner CSS collage showing the range of art directions
- Problem framing — *"Banner work is death by a thousand tabs"*
- 5-step "How it works" walkthrough
- Self-typing terminal demo (no real video — pure CSS + JS) of the full `/banner-design-pro` flow
- Results marquee with 6 real PNG outputs from the *"Begin where you are"* campaign
- File structure breakdown of the skill itself
- Install instructions (macOS / Linux / Project / Windows tabs)
- Companion-skill grid (ui-ux-pro-max, frontend-design, ai-artist, ai-multimodal, chrome-devtools)

## Stack

Single static `index.html`. No build step. Three Google Fonts (Instrument Serif, Inter, IBM Plex Mono). Vanilla JS for the terminal typewriter and tabs.

## Files

```
banner-design-pro-casestudy/
├── index.html               ← the entire case study
├── README.md
└── banners/
    ├── Variant A — Photo-Based.png
    ├── Variant B — Editorial.png
    ├── Variant C — Bold Type.png
    ├── Variant D — Brutalist Split.png
    ├── Variant E — Mesh Kinetic.png
    └── Variant F — Knockout.png
```

## Run locally

```bash
git clone https://github.com/sauravg666/banner-design-pro-casestudy.git
cd banner-design-pro-casestudy
python -m http.server 8765
# then open http://localhost:8765
```

## Author

Saurav Keshari · [@sauravg666](https://github.com/sauravg666)

## License

MIT
