# A320 Airplane Showcase

An interactive 3D web application featuring an Airbus A320 model, utilizing Three.js for rendering and GSAP for scroll-based animation effects.

## Features

- **3D Rendering**: Real-time rendering of `assets/plane.obj` using Three.js.
- **Interactive Animation**: Scroll-driven visual storytelling powered by GSAP ScrollTrigger.
- **Asset Management**: Integration of environment textures and optimized aerial background imagery.
- **Development Server**: Lightweight Express.js backend for static asset hosting.

## Technology Stack

- **Frontend**: Vanilla JavaScript, Three.js, GSAP
- **Backend**: Node.js, Express.js
- **Runtime/Package Management**: Bun

## Prerequisites

- [Bun](https://bun.sh/) (v1.0+) or Node.js (v18+)

## Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/AndyMagwayer/A320-airplane.git
   cd A320-airplane
   ```

2. **Install dependencies**:
   ```bash
   bun install
   ```

## Running the Application

Start the development server:

```bash
bun run dev
```

Access the application at `http://localhost:3000`.

## Project Structure

```text
.
├── assets/           # Primary 3D model (plane.obj) and core textures
├── src/assets/       # Environment and aerial background imagery
├── scripts/          # Asset processing utilities
├── .github/          # CI/CD automation workflows
├── index.html        # Entry point
├── main.css          # Global application styles
├── script.js         # Three.js & GSAP animation logic
├── server.js         # Express server configuration
└── package.json      # Project metadata and dependencies
```

## Contribution

Contributions are welcome. Please ensure that modifications to 3D assets or animation logic are compatible with modern WebGL rendering standards and maintain the established directory hierarchy.

## License

This project is intended for educational purposes. Airbus trademarks remain the property of their respective owners.