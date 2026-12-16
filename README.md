# A320 Airplane Project

Interactive 3D A320 airplane showcase leveraging Three.js and GSAP ScrollTrigger for cinematic animation sequences.

## Overview
This project provides a 3D visualization platform for an Airbus A320 model. It integrates WebGL rendering via Three.js with scroll-based choreography using GSAP, allowing users to explore the model through narrative scrolling.

## Features
- **3D Visualization**: Renders `assets/plane.obj` in a WebGL-enabled environment.
- **Scroll Animations**: Uses GSAP ScrollTrigger for synchronized motion sequences.
- **Asset Management**: Organizes environmental textures and images within the `src/assets/` directory.
- **Development Utility**: Includes `scripts/generate_plane_obj.js` for custom model processing.

## Technology Stack
- **Core**: Vanilla JavaScript, Three.js, GSAP
- **Server**: Node.js with Express
- **Environment**: Bun

## Prerequisites
- [Bun](https://bun.sh/) (v1.0.0 or higher recommended)
- Node.js v18+

## Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/AndyMagwayer/A320-airplane.git
   cd A320-airplane
   ```

2. Install dependencies:
   ```bash
   bun install
   ```

## Running & Development

Start the development server:
```bash
bun run dev
```
The application will be available at `http://localhost:3000`.

## Project Structure
```text
A320-airplane/
├── assets/           # Raw 3D model files
├── scripts/          # Asset generation and processing utilities
├── src/assets/       # Processed graphical assets and textures
├── index.html        # Main entry point
├── main.css          # Global styling
├── script.js         # Core interaction and 3D logic
└── server.js         # Express development server
```

## Contribution
Contributions are welcome. Please ensure:
1. New assets are placed in the appropriate `src/assets` subdirectories.
2. Code changes maintain compatibility with existing Three.js scene architecture.
3. Pull requests include clear descriptions of functionality changes.