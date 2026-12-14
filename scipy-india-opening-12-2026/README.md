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

1. On the "Help and Wi-Fi" slide, add the Wi-Fi network name.
2. On the "Feedback, and where to find us" slide, add the feedback form QR code and link. Put the QR image in `public/qr/`.
3. On the "Who's in the room" slide, add the attendee chart. The comment on that slide gives the chart type and the data it needs.
4. On "The weekend in numbers" slide, add the final registration count.
5. In the speaker notes of the sponsors slide, add when and how the JetBrains raffle happens.

This repo and the hosted slides are public. Do not put the Wi-Fi password on the slides. Volunteers give it out at the venue.

## Export a PDF

```bash
npx playwright install chromium
npm run export
```

This writes `slides-export.pdf`.
