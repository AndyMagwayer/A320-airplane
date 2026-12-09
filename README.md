# A320 Airplane 3D Showcase

This project provides an interactive 3D visualization of an Airbus A320 model, utilizing Three.js and GSAP ScrollTrigger to provide a smooth, scroll-based experience.

## Overview
The A320-airplane repository is a frontend-focused educational project designed to showcase a 3D model of an A320 aircraft. It leverages web-based 3D rendering to create an immersive visual experience, moving away from static images to dynamic interactive models.

## Technology Stack
- **Engine**: Three.js (3D rendering)
- **Animation**: GSAP (ScrollTrigger for smooth scrolling interactions)
- **Runtime**: Bun / Node.js (for local server serving)
- **Server**: Express.js

## Project Structure
```text
.
├── assets/           # 3D models and base textures
├── src/assets/       # UI/Background imagery
├── scripts/          # Utility scripts for asset processing
├── index.html        # Entry point
├── main.css          # Styling
├── script.js         # Core Three.js and GSAP initialization logic
└── server.js         # Express server for local development
```

## Prerequisites
- [Bun](https://bun.sh/) (recommended) or [Node.js](https://nodejs.org/) (v18 or higher)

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

## Running the Project

To start the local development server:

```bash
# Using Bun
bun run dev

# Using Node.js
node server.js
```

Access the application at `http://localhost:3000`.

## Contribution Guidelines
Contributions are welcome. Please ensure that any changes to the 3D model processing scripts or core rendering logic are well-documented in the `scripts/` directory. For styling changes, please adhere to the existing CSS structure in `main.css`.

## License
This project is for educational purposes. All assets are used for demonstration only.