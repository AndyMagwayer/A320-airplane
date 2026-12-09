# A320 Airplane 3D Showcase

This project provides an interactive 3D visualization of an Airbus A320 model, utilizing Three.js and GSAP ScrollTrigger to provide a smooth, scroll-based experience.

## Overview
The A320-airplane repository is a frontend-focused project designed to showcase a 3D model of an A320 aircraft. It leverages web-based 3D rendering to create an immersive visual experience via Three.js and GSAP.

## Features
- **3D Rendering**: Interactive visualization of `plane.obj` using Three.js.
- **Scroll Animations**: GSAP ScrollTrigger integration for dynamic viewing transitions.
- **Asset Management**: Includes optimized backgrounds and textures located in `src/assets/images`.
- **Development Server**: Lightweight Express.js server for local development.

## Technology Stack
- **Core**: Three.js, GSAP
- **Runtime**: Node.js (with support for Bun)
- **Server**: Express.js

## Project Structure
```text
.
├── assets/           # Raw 3D assets and textures
├── src/assets/       # Processed UI and background imagery
├── scripts/          # Utility scripts for asset generation
├── .github/          # CI/CD and maintenance workflows
├── index.html        # Project entry point
├── main.css          # Application styles
├── script.js         # Three.js and GSAP core logic
└── server.js         # Express development server
```

## Prerequisites
- Node.js (v18 or higher) or [Bun](https://bun.sh/)

## Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/AndyMagwayer/A320-airplane.git
   cd A320-airplane
   ```

2. Install dependencies:
   ```bash
   npm install
   # OR
   bun install
   ```

## Running the Project

Start the local development server:

```bash
# Using npm
npm run dev

# Using Bun
bun run dev
```

Access the application at `http://localhost:3000`.

## Contribution Guidelines
Contributions are welcome. Please ensure that:
- Any modifications to 3D rendering logic are tested against `script.js`.
- New assets are placed in the appropriate `assets/` or `src/assets/` directories.
- Code formatting remains consistent with existing project patterns.

## License
This project is for educational purposes. All assets are used for demonstration only.