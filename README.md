# A320 Airplane Project

Interactive 3D A320 airplane showcase built with Three.js and GSAP ScrollTrigger.

## Overview
This project provides a 3D visualization and interactive exploration of an Airbus A320 airplane model. It utilizes WebGL for rendering and GSAP for scroll-based animations, providing a smooth user experience for viewing the aircraft model.

## Technology Stack
- **Rendering**: Three.js
- **Animation**: GSAP (ScrollTrigger)
- **Runtime**: Node.js / Bun
- **Server**: Express

## Project Structure
```text
A320-airplane/
├── assets/           # 3D models and textures
├── scripts/          # Build and generation scripts
├── src/              # Source images and assets
├── index.html        # Entry point
├── main.css          # Styling
├── script.js         # Core application logic
└── server.js         # Express server for local development
```

## Prerequisites
- Node.js v18+ or Bun
- npm, yarn, or bun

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

Start the local development server:
```bash
# Using Bun
bun run dev

# Using Node.js
node server.js
```
Open `http://localhost:3000` in your browser.

## Contribution
Contributions are welcome. Please ensure that all new assets are placed within the `src/assets` directory and that logic remains modular in `script.js`.

## License
This project is provided for research and demonstration purposes.