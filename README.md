# A320 Airplane Project

Interactive 3D A320 airplane showcase built with Three.js and GSAP ScrollTrigger.

## Overview
This project provides a 3D visualization and interactive exploration of an Airbus A320 airplane model. It leverages WebGL for rendering and GSAP for scroll-based animation sequences, creating a cinematic viewing experience.

## Features
- **3D Visualization**: Real-time rendering of A320 models using Three.js.
- **Scroll-based Interaction**: GSAP ScrollTrigger integration for smooth animation transitions.
- **Asset Management**: Structured asset pipeline for textures, 3D models, and environmental images.

## Technology Stack
- **Frontend**: Vanilla JavaScript, Three.js, GSAP
- **Styling**: CSS3
- **Backend/Tooling**: Node.js, Express
- **Package Manager**: Bun (recommended)

## Prerequisites
- Node.js v18+ or [Bun](https://bun.sh/)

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

Access the application at `http://localhost:3000`.

## Project Structure
```text
A320-airplane/
├── assets/           # 3D models and static textures
├── scripts/          # Utility scripts for asset generation
├── src/              # Source images and graphical assets
├── index.html        # Main entry point
├── main.css          # Global styles
├── script.js         # Core Three.js and GSAP logic
└── server.js         # Express development server
```

## Contribution
Contributions are welcome. Please ensure that:
1. All new assets are categorized into the appropriate `src/assets` subdirectories.
2. Logic remains modular and follows existing code style conventions.
3. Pull requests include a description of the changes made.

## License
This project is provided for research and demonstration purposes.