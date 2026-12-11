# A320 Airplane Project

Interactive 3D A320 airplane showcase built with Three.js and GSAP ScrollTrigger.

## Project Overview
This repository provides a 3D visualization and showcase for an Airbus A320 airplane model. It utilizes web-based graphics technologies to render the aircraft and animate its movement based on scroll interactions.

## Technology Stack
- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **3D Engine:** Three.js
- **Animation:** GSAP (ScrollTrigger)
- **Runtime:** Bun / Node.js
- **Server:** Express.js

## Project Structure
```text
A320-airplane/
├── assets/          # 3D models and base textures
├── src/assets/      # Additional image assets
├── scripts/         # Utility scripts
├── index.html       # Main entry point
├── main.css         # Application styles
├── script.js        # Three.js and GSAP logic
├── server.js        # Express static file server
└── package.json     # Project dependencies and scripts
```

## Prerequisites
- [Bun](https://bun.sh/) (recommended) or [Node.js](https://nodejs.org/) v18+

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

## Running the Project
To start the development server:
```bash
# Using Bun
bun run dev

# Or using Node.js
node server.js
```
Open `http://localhost:3000` in your browser.

## Contribution Guidelines
Contributions are welcome. Please ensure that any changes to the 3D model processing scripts are tested and that code style remains consistent with existing patterns.

## License
This project is for educational and research purposes. All trademarks belong to their respective owners.
<!-- David Maintenance Verified: 2026-12-11 13:39:29 (Asia/Tashkent) -->
