# A320 Airplane 3D Showcase

This project provides an interactive 3D visualization of an Airbus A320 model, utilizing Three.js and GSAP ScrollTrigger to provide a smooth, scroll-based experience.

## Overview
The A320-airplane repository is a frontend-focused project designed to showcase a 3D model of an A320 aircraft. It leverages web-based 3D rendering to create an immersive visual experience.

## Features
- **3D Rendering**: Interactive visualization of `assets/plane.obj` using Three.js.
- **Scroll Animations**: GSAP ScrollTrigger integration for dynamic viewing transitions.
- **Asset Management**: Includes optimized backgrounds and textures located in `src/assets/images`.
- **Development Server**: Lightweight Express.js server for local development.

## Technology Stack
- **Core**: Three.js, GSAP
- **Runtime**: Node.js / Bun
- **Server**: Express.js

## Project Structure
```text
.
├── assets/           # Raw 3D assets and textures
├── src/assets/       # UI and background imagery
├── scripts/          # Asset generation utility scripts
├── .github/          # CI/CD and maintenance workflows
├── index.html        # Project entry point
├── main.css          # Application styles
├── script.js         # Core Three.js and GSAP logic
└── server.js         # Express development server
```

## Prerequisites
- Node.js (v18+) or [Bun](https://bun.sh/)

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
npm run dev
# OR
bun run dev
```

Access the application at `http://localhost:3000`.

## Contribution Guidelines
Contributions are welcome. Please ensure that:
- Any modifications to rendering logic are tested against `script.js`.
- New assets are organized within the appropriate directories under `src/assets/`.
- Code formatting remains consistent with existing project patterns.

## License
This project is for educational purposes. All assets are used for demonstration only.