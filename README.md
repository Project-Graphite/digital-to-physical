![Digital to Physical](.images/app.png)

# Digital to Physical

Turn a digital comic archive into a PDF you can print and bind. It runs entirely in your browser, so your files never leave your machine.

Live app: https://digital-to-physical.project-graphite.com

Use it only for comics you own, made, or have the right to print for personal use. This repository contains no comics or artwork.

## What it does

- Opens `.cbz`, `.cbr`, `.zip` and `.rar` archives by drag and drop.
- Splits double-page spreads and supports left-to-right and right-to-left (manga) reading.
- Pads the book to a multiple of 4 pages so it folds cleanly, using blanks or your own filler images.
- Lets you pick the back cover: auto-composed, solid color, a page from the archive, or your own image.
- Shows a live preview of the page grid and the booklet, plus an audit of page count and facing spreads.
- Offers presets: Print & bind, Faithful copy and Two-up on screen.

## How it works

```mermaid
flowchart LR
  A[Comic archive<br/>cbz / cbr / zip / rar] --> B[Extract pages]
  B --> C[Plan layout<br/>spreads, padding, covers]
  C --> D[Preview and audit]
  D --> E[Build PDF]
```

The archive is unpacked in the browser (`fflate` for ZIP, `node-unrar-js` for RAR). The planner places every page for binding, and the PDF is written in the browser and offered as a download.

## Run it

You need Node.js 20.19 or newer (Vite 8).

```bash
cd web-app
npm install
npm run dev
```

Open http://localhost:5173. Other scripts: `npm run build`, `npm run lint`, `npm run preview`.

## Project layout

| Folder | Contents |
|---|---|
| `web-app/src/engine` | Archive reading, page planning, audit and PDF writing |
| `web-app/src/components` | The interface |

## License

MIT, see [LICENSE](LICENSE). It covers the source only, not any comics you process with it.

Part of [Project Graphite](https://project-graphite.com).
