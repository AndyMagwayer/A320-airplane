# A320 Airplane Project

Interactive 3D A320 airplane showcase built with Three.js and GSAP ScrollTrigger.

## Overview
This project provides a 3D visualization and interactive exploration of an Airbus A320 airplane model. It leverages WebGL for rendering and GSAP for scroll-based animation sequences, creating a cinematic viewing experience.

## Features
- **3D Rendering**: Real-time visualization of `assets/plane.obj` using Three.js.
- **Scroll Interaction**: GSAP ScrollTrigger implementation for smooth, timeline-based animation sequences.
- **Asset Management**: Centralized management for background textures and environmental imagery within `src/assets/images/`.

## Technology Stack
- **Frontend**: Vanilla JavaScript, Three.js, GSAP
- **Styling**: CSS3
- **Backend**: Node.js/Express
- **Package Management**: Bun

## Prerequisites
- [Bun](https://bun.sh/) (latest recommended)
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

Access the application at `http://localhost:3000`.

## Project Structure
```text
A320-airplane/
├── assets/           # Raw 3D models and base assets
├── scripts/          # Asset generation utilities
├── src/assets/       # Processed graphical assets
├── index.html        # Main entry point
├── main.css          # Global styling
├── script.js         # Core interaction logic
└── server.js         # Express development server
```

## Contribution
Contributions are welcome. Please ensure that:
1. All new assets are placed in the appropriate `src/assets` subdirectories.
2. Logic follows existing code style conventions.
3. Pull requests include a clear description of the changes made.

## License
This project is provided for research and demonstration purposes.
<!-- David Maintenance Verified: 2026-12-15 16:57:57 (Asia/Tashkent) -->
