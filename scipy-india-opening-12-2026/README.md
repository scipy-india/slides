# SciPy India 2026 opening slides

The welcome slides for [SciPy India 2026](https://scipy.in/2026), made with [Slidev](https://sli.dev). The first slide loops while people come in.

The slides are at [scipy-india.github.io/slides/scipy-india-opening-12-2026](https://scipy-india.github.io/slides/scipy-india-opening-12-2026/).

## Run the slides

```bash
npm install
npm run dev
```

The slides open at `http://localhost:3030`. Presenter mode with notes is at `http://localhost:3030/#/presenter/`.

## Before the event

1. On the "Help and Wi-Fi" slide, replace `WIFI_NETWORK_NAME` and `WIFI_PASSWORD` with the real values.
2. In the speaker notes of the sponsors slide, add when and how the JetBrains raffle happens.

This repo and the hosted slides are public, and the Wi-Fi details are on the slides. Use the guest network only.

## Export a PDF

```bash
npx playwright install chromium
npm run export
```

This writes `slides-export.pdf`.
