# A320 Airplane 3D Showcase

An interactive 3D WebGL visualization featuring an Airbus A320 model, utilizing Three.js and GSAP ScrollTrigger, served via an Express static server.

## Overview

This application renders an interactive 3D model of an Airbus A320 (`assets/plane.obj`) in a WebGL scene. Camera perspectives and model orientation are synchronized to user scroll position using GSAP ScrollTrigger, providing a narrative flight experience against responsive backdrop layers.

## Features

- **3D Aircraft Rendering**: Loads and renders the Wavefront OBJ model via Three.js.
- **Scroll-Synchronized Animation**: Leverages GSAP ScrollTrigger to choreograph camera movement with scroll depth.
- **Asset Management**: Includes structured image assets for sky and terrain backgrounds.
- **Procedural Utility**: Contains `scripts/generate_plane_obj.js` for handling geometry generation.
- **Express Server**: Lightweight static file server for local development.

## Technology Stack

- **Frontend**: Vanilla JavaScript (ES6+), HTML5 Canvas, CSS3
- **Graphics**: Three.js
- **Animation**: GSAP (ScrollTrigger)
- **Runtime**: Node.js or Bun
- **Server**: Express 5

## Prerequisites

- [Node.js](https://nodejs.org/) (v18.0.0+) or [Bun](https://bun.sh/) (v1.0.0+)
- A WebGL-compatible modern web browser

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/AndyMagwayer/A320-airplane.git
   cd A320-airplane
   ```

2. **Install dependencies:**
   ```bash
   bun install
   # OR
   npm install
   ```

## Running & Development

Start the local development server:
```bash
bun run dev
# OR
npm run dev
```

The server defaults to `http://localhost:3000`. To run the OBJ generator script independently:
```bash
node scripts/generate_plane_obj.js
```

## Project Structure

```text
├── assets/           # 3D models and base textures
├── scripts/          # Geometry and build utility scripts
├── src/assets/       # Background imagery and texture variations
├── index.html        # Primary entry point
├── main.css          # Styling and scroll container configuration
├── package.json      # Dependency management
├── script.js         # Three.js core logic and GSAP timelines
└── server.js         # Express server implementation
```

## Contribution

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/name`).
3. Maintain 60 FPS performance standards in Three.js implementations.
4. Submit a pull request with a clear description of changes.
<!-- David Maintenance Verified: 2026-12-16 10:05:54 (Asia/Tashkent) -->
