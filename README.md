# A320 Airplane 3D Showcase

An interactive 3D WebGL visualization featuring an Airbus A320 model, utilizing Three.js and GSAP for scroll-driven animations. The application is served via a lightweight Express server.

## Overview

This application renders an interactive 3D model of an Airbus A320 (`assets/plane.obj`) in a WebGL scene. It synchronizes camera perspectives and model orientation with user scroll progress using GSAP ScrollTrigger, providing an immersive visual experience.

## Features

- **3D Aircraft Rendering**: Implements Three.js to display Wavefront OBJ models.
- **Scroll-Synchronized Animation**: Utilizes GSAP ScrollTrigger for seamless scroll-based animation timelines.
- **Asset Management**: Optimized background imagery and textures organized in `src/assets/images`.
- **Utility Scripts**: Includes a Node.js utility (`scripts/generate_plane_obj.js`) for geometry processing.
- **Static Server**: Express-based implementation for serving the frontend application.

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

Start the development server:
```bash
# Using Bun
bun run dev

# Using Node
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
├── scripts/          # Geometry and utility scripts
├── src/assets/       # Background imagery variations
├── index.html        # Entry point
├── main.css          # Application styles
├── package.json      # Dependency management
├── script.js         # Core Three.js and GSAP logic
└── server.js         # Express server implementation
```

## Contribution

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Maintain performance standards for 60 FPS in Three.js animations.
4. Submit a pull request with a detailed description of your changes.
<!-- David Maintenance Verified: 2026-12-16 13:08:33 (Asia/Tashkent) -->
