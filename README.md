# A320 Airplane Showcase

An interactive 3D web application featuring an Airbus A320 model, utilizing Three.js for rendering and GSAP for scroll-based animation effects.

## Project Overview

This project provides a 3D visualization platform for an A320 airplane model. It leverages modern web technologies to deliver an interactive scrolling experience, handling complex 3D assets and high-resolution background textures for an immersive viewer experience.

## Features

- **3D Rendering**: Interactive visualization of `assets/plane.obj` using Three.js.
- **Scroll Animations**: Dynamic visual storytelling driven by GSAP ScrollTrigger.
- **Environmental Assets**: Curated aerial, sky, and ground textures stored in `src/assets/images`.
- **Lightweight Backend**: Express.js server for efficient static asset delivery.

## Technology Stack

- **Frontend**: Vanilla JavaScript, Three.js, GSAP
- **Backend**: Node.js, Express.js
- **Runtime**: Bun

## Prerequisites

- [Bun](https://bun.sh/) (v1.0 or higher)

## Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/AndyMagwayer/A320-airplane.git
   cd A320-airplane
   ```

2. Install project dependencies:
   ```bash
   bun install
   ```

## Running & Development

Start the development server:

```bash
bun run dev
```

Access the application at `http://localhost:3000`.

## Project Structure

```text
.
├── assets/           # Primary 3D model and legacy assets
├── src/assets/       # Optimized environmental image textures
├── scripts/          # Asset processing and generation utilities
├── .github/          # CI/CD workflows
├── index.html        # Entry point
├── main.css          # Global styles
├── script.js         # Three.js and GSAP logic
├── server.js         # Express.js server configuration
└── package.json      # Dependencies and scripts
```

## Contribution

Contributions are welcome. Please ensure that modifications to 3D assets or animation logic are compatible with WebGL standards and adhere to the established directory structure. Submit changes via pull request.

## License

This project is intended for educational purposes. Airbus trademarks remain the property of their respective owners.
<!-- David Maintenance Verified: 2026-12-15 15:58:18 (Asia/Tashkent) -->
