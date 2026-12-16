# A320 Airplane 3D Showcase

An interactive 3D WebGL visualization and storytelling experience featuring an Airbus A320 model, built with Three.js, GSAP ScrollTrigger, and an Express static server.

## Overview

This application renders an interactive 3D model of an Airbus A320 (`assets/plane.obj`) in a WebGL scene. Camera perspectives, model orientation, and narrative transitions are choreographed to user scroll position using GSAP ScrollTrigger against responsive backdrop layers.

## Features

- **3D Aircraft Visualization**: Loads and renders the Wavefront OBJ model (`assets/plane.obj`) using Three.js OBJLoader.
- **Scroll-Driven Choreography**: Synchronizes camera movements and flight paths with scroll gestures via GSAP ScrollTrigger.
- **Layered Environmental Visuals**: Incorporates cloud, sky, and terrain imagery (`assets/` and `src/assets/images/`) for atmospheric depth.
- **Model Generation Utility**: Contains `scripts/generate_plane_obj.js` to inspect, generate, or pre-process procedural OBJ geometry.
- **Lightweight Development Server**: Express-based local static server with configurable environment variables.

## Technology Stack

- **Frontend**: Vanilla JavaScript (ES6+), HTML5 Canvas, CSS3
- **Graphics & Animation**: Three.js, GSAP (GreenSock) with ScrollTrigger
- **Runtime & Package Management**: Node.js (v18+) or Bun
- **Server**: Express 5

## Prerequisites

- [Node.js](https://nodejs.org/) (v18.0.0 or higher) or [Bun](https://bun.sh/) (v1.0.0 or higher)
- A WebGL-compatible modern web browser (Chrome, Firefox, Safari, Edge)

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/AndyMagwayer/A320-airplane.git
   cd A320-airplane
   ```

2. **Install dependencies:**
   Using Bun:
   ```bash
   bun install
   ```
   Or using npm:
   ```bash
   npm install
   ```

3. **Environment Setup (Optional):**
   Copy the example environment configuration if custom port or host settings are needed:
   ```bash
   cp .env.example .env
   ```

## Running & Development

Start the local server:
```bash
bun run dev
# or: npm run dev
```

By default, the server listens at `http://localhost:3000` (or the port specified in your environment variables).

To run the OBJ generator script independently:
```bash
node scripts/generate_plane_obj.js
```

## Project Structure

```text
A320-airplane/
├── assets/                     # Core runtime 3D assets and textures
│   ├── clouds.svg
│   ├── ground.jpg
│   ├── plane.obj
│   └── sunset.jpg
├── scripts/                    # Build and geometry generation scripts
│   └── generate_plane_obj.js
├── src/
│   └── assets/
│       └── images/             # Background variations and aerial textures
├── .env.example                # Sample environment configuration
├── index.html                  # HTML layout and WebGL canvas mount point
├── main.css                    # Layout styling and scroll container styles
├── package.json                # Project dependencies and npm scripts
├── script.js                   # Three.js scene setup and GSAP scroll timelines
└── server.js                   # Express static asset server
```

## Contributing

1. Fork the repository and create a feature branch (`git checkout -b feature/my-feature`).
2. Ensure code follows standard JavaScript style conventions and preserves 60 FPS WebGL rendering performance.
3. Validate that 3D assets and textures are optimized for web delivery before committing.
4. Open a pull request describing your changes.