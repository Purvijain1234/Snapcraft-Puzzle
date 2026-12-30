# SnapCraft Puzzle

A responsive, single-file shape jigsaw puzzle web game built with HTML5 Canvas, CSS, and vanilla JavaScript. Upload any image, pick a puzzle shape, choose a difficulty and timer mode, and snap every piece into place.

## Features

- **Custom & Starter Images:** Play with 3 built-in starter artworks or upload/drag-and-drop any image of your choice.
- **6 Puzzle Shapes:** Choose between **Heart**, **Star**, **Circle**, **Hexagon**, **Diamond**, and **Classic** (rounded square).
- **Difficulty Levels:** Play on **Easy (4×4)**, **Medium (6×6)**, or **Hard (8×8)**.
- **Flexible Timer Modes:** Track speed with **Stopwatch**, race against **Countdown (1:00 / 2:00 / 3:00)**, or play casually in **Timer: Off (Relaxed)** mode with **Pause / Resume** support.
- **Best Time Tracking:** Automatically saves your fastest completion time per shape and difficulty in `localStorage`.
- **Helpful Game Aids:** Toggle a faint **Guide** watermark inside the shape outline and synthesized Web Audio **Sound** effects.
- **Light & Dark Theme:** Switch themes anytime from the top navigation bar (persisted in `localStorage`).
- **Responsive One-Frame Layout:** Split-screen studio layout on desktop and landscape screens, and an adaptive touch-friendly layout with collapsible setup controls on phones and tablets.

## Getting Started

No build step, server, or dependencies are required.

1. Open [index.html](./index.html) directly in any modern browser, or
2. Host the `Snap Puzzle` folder on any static hosting service (such as GitHub Pages, Netlify, or Vercel).

## How to Play

1. Select a starter artwork or upload/drop your own image.
2. Pick a **Shape**, **Difficulty**, and **Timer** option.
3. Drag pieces into the target shape outline—pieces automatically snap into place when aligned.

## Project Structure

```text
Snap Puzzle/
├── index.html   # Complete game (HTML, CSS, and Canvas jigsaw engine)
└── README.md    # Project documentation
```

## Author

Made by **Purvi Jain**
