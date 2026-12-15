# A320 Airplane Showcase

An interactive 3D web application featuring an Airbus A320 model, utilizing Three.js for rendering and GSAP for scroll-based animation effects.

## Features

- **3D Rendering**: Interactive visualization of `assets/plane.obj` using Three.js.
- **Scroll Animations**: Dynamic visual storytelling driven by GSAP ScrollTrigger.
- **Environment Integration**: Optimized aerial and environmental assets managed in `src/assets/images`.
- **Static Server**: Lightweight Express.js backend for efficient asset delivery.

## Technology Stack

- **Frontend**: Vanilla JavaScript, Three.js, GSAP
- **Backend**: Node.js, Express.js
- **Runtime**: Bun

## Prerequisites

- [Bun](https://bun.sh/) (v1.0+)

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

## Development

Start the development server:

```bash
bun run dev
```

Access the application at `http://localhost:3000`.

## Project Structure

```text
.
├── assets/           # Primary 3D model and legacy assets
├── src/assets/       # Optimized aerial and environmental image textures
├── scripts/          # Asset processing and generation utilities
├── .github/          # CI/CD workflow configurations
├── index.html        # Main entry point
├── main.css          # Global application styles
├── script.js         # Core Three.js and GSAP logic
├── server.js         # Express server configuration
└── package.json      # Project dependencies and metadata
```

## Contribution

Contributions are welcome. Please ensure that modifications to 3D assets or animation logic are compatible with WebGL standards and maintain the established directory structure.

## License

This project is intended for educational purposes. Airbus trademarks remain the property of their respective owners.