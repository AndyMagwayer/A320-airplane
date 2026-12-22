# A320 Airplane 3D Showcase

An interactive 3D visualization project featuring an Airbus A320 model, built with Three.js and GSAP for scroll-driven animations. The project is served via a lightweight Express server.

## Overview

This application renders a 3D model of an Airbus A320 (`assets/plane.obj`) within a WebGL environment. It leverages GSAP ScrollTrigger to sync camera movements and model orientation with the user's scroll progress, creating an immersive, performance-oriented experience.

## Features

- **3D Aircraft Rendering**: Uses Three.js for OBJ model implementation.
- **Scroll-Sync Animation**: Employs GSAP ScrollTrigger for controlled animation timelines.
- **Asset-Driven Design**: Features a collection of cloud, ground, and landscape textures for visual depth.
- **Geometry Processing**: Includes a dedicated utility script (`scripts/generate_plane_obj.js`) for model management.
- **Lightweight Server**: Built with Express 5 for fast, local content delivery.

## Technology Stack

- **Core**: Vanilla JavaScript, HTML5, CSS3
- **Graphics**: Three.js
- **Animation**: GSAP (ScrollTrigger)
- **Runtime**: Node.js or Bun
- **Server**: Express 5

## Prerequisites

- Node.js (v18+) or Bun (v1+)
- A WebGL-enabled browser

## Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/AndyMagwayer/A320-airplane.git
   cd A320-airplane
   ```

2. Install dependencies:
   ```bash
   bun install
   # OR
   npm install
   ```

## Running & Development

Start the development server:

```bash
# Using Bun
bun run dev

# Using Node
npm run dev
```

Access the application at `http://localhost:3000`.

To execute the OBJ generator utility:
```bash
node scripts/generate_plane_obj.js
```

## Project Structure

```text
├── assets/           # 3D models and base textures
├── scripts/          # Geometry and utility scripts
├── src/assets/       # Optimized imagery variations
├── index.html        # Entry point
├── main.css          # Application styles
├── package.json      # Dependency management
├── script.js         # Core Three.js/GSAP logic
└── server.js         # Express server implementation
```

## Contribution

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Maintain performance standards for 60 FPS in Three.js animations.
4. Submit a pull request with a concise description of your changes.
<!-- David Maintenance Verified: 2026-12-22 23:03:18 (Asia/Tashkent) -->
