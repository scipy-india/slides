# SciPy India 2026 opening slides

The welcome slides for [SciPy India 2026](https://scipy.in/2026), made with [Slidev](https://sli.dev). The first slide loops while people come in.

The slides are at [scipy-india.github.io/slides/scipy-india-opening-12-2026](https://scipy-india.github.io/slides/scipy-india-opening-12-2026/).

## Run the slides

```bash
npm install
npm run dev
```

The slides open at `http://localhost:3030`. Press `p` for presenter mode with notes.

## Before the event

1. Fill in the Wi-Fi, food, help desk, and washroom details on "The practical bits" slide.
2. Add the raffle details to the speaker notes on the "Community partners" slide.

This repo and the hosted slides are public, so leave the Wi-Fi password off the slides.

## Export a PDF

```bash
npx playwright install chromium
npm run export
```

This writes `slides-export.pdf`.
