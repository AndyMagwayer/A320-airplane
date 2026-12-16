# A320 Airplane 3D Showcase

An interactive 3D WebGL visualization featuring an Airbus A320 model, utilizing Three.js and GSAP. The application is served via an Express static server and leverages scroll-based animation techniques.

## Overview

This application renders an interactive 3D model of an Airbus A320 (`assets/plane.obj`) in a WebGL scene. Camera perspectives and model orientation are synchronized to user scroll position using GSAP ScrollTrigger, providing an immersive flight experience against layered background assets.

## Features

- **3D Aircraft Rendering**: Implements Three.js to load and display Wavefront OBJ models.
- **Scroll-Synchronized Animation**: Utilizes GSAP ScrollTrigger for scroll-based animation timelines.
- **Asset Management**: Includes optimized background imagery and textures located in `src/assets/images`.
- **Utility Scripts**: Includes a Node.js utility (`scripts/generate_plane_obj.js`) for geometry management.
- **Static Server**: Lightweight Express implementation for serving the frontend application.

## Technology Stack

- **Frontend**: Vanilla JavaScript, HTML5, CSS3
- **Graphics**: Three.js
- **Animation**: GSAP (ScrollTrigger)
- **Runtime**: Node.js or Bun
- **Server**: Express 5

## Prerequisites

- Node.js (v18+) or Bun (v1+)
- A WebGL-compatible modern web browser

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

Start the local development server:
```bash
# Using Bun
bun run dev

# Using Node/npm
npm run dev
```

Access the application at `http://localhost:3000`.

To run the OBJ generator utility independently:
```bash
node scripts/generate_plane_obj.js
```

## Project Structure

```text
├── assets/           # 3D models and base textures
├── scripts/          # Geometry and build utility scripts
├── src/assets/       # Background imagery and texture variations
├── index.html        # Primary entry point
├── main.css          # Application styling
├── package.json      # Dependency management
├── script.js         # Three.js core logic and GSAP timelines
└── server.js         # Express server implementation
```

## Contribution

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Maintain 60 FPS performance standards in Three.js implementations.
4. Submit a pull request with a clear description of changes.
<!-- David Maintenance Verified: 2026-12-16 11:46:11 (Asia/Tashkent) -->
