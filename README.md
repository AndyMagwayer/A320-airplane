# A320 Airplane Showcase

This repository provides a 3D interactive web showcase for an Airbus A320 airplane model, built using Three.js and GSAP. It serves as a visual demonstration of a web-based 3D environment.

## Overview

The project features an interactive 3D model of an A320, utilizing the browser's GPU for rendering. It is structured as a lightweight web application capable of running locally or via a simple Node.js/Express server.

## Features

- **3D Model Integration**: Displays `plane.obj` using Three.js rendering pipelines.
- **Interactive Environment**: Implements scroll-based animations using GSAP ScrollTrigger.
- **Asset Management**: Includes optimized sky, cloud, and terrain textures.
- **Lightweight Architecture**: Minimalist footprint with no complex frameworks.

## Tech Stack

- **Frontend**: Vanilla JavaScript, Three.js, GSAP
- **Backend**: Express.js (for static file delivery)
- **Runtime**: Node.js / Bun

## Project Structure

```text
.
├── assets/           # 3D models and textures
├── src/assets/       # Additional environment images
├── scripts/          # Utility scripts (e.g., model processing)
├── index.html        # Main entry point
├── main.css          # Styling
├── script.js         # Core Three.js and GSAP logic
├── server.js         # Express web server
└── package.json      # Dependencies and project metadata
```

## Prerequisites

- Node.js (v18+) or Bun (v1.0+)

## Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/AndyMagwayer/A320-airplane.git
   cd A320-airplane
   ```

2. **Install dependencies**:
   ```bash
   bun install
   # OR
   npm install
   ```

3. **Start the development server**:
   ```bash
   bun run dev
   # OR
   node server.js
   ```

4. **Access the application**:
   Open your browser to `http://localhost:3000`.

## Contribution

Contributions are welcome. Please ensure that any changes to the 3D model or animation logic are thoroughly tested across modern browsers. Maintain the existing file structure when adding new assets.

## License

Educational research purposes. Airbus trademarks are property of their respective owners.