# A320 Airplane Showcase

An interactive 3D web application featuring an Airbus A320 model, utilizing Three.js for rendering and GSAP for scroll-based animation effects.

## Features

- **3D Rendering**: Real-time rendering of `assets/plane.obj` using Three.js.
- **Animation**: Scroll-driven interaction logic powered by GSAP ScrollTrigger.
- **Asset Integration**: Configurable environment textures and aerial background imagery located in `src/assets/images`.
- **Development Server**: Lightweight Express.js backend for static asset serving and local development.

## Technology Stack

- **Frontend**: Vanilla JavaScript, Three.js, GSAP
- **Backend**: Node.js, Express.js
- **Runtime/Package Management**: Bun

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
   ```

## Running the Application

Start the development server:

```bash
# Using Bun
bun run dev

# Using Node
node server.js
```

Access the application at `http://localhost:3000`.

## Project Structure

```text
.
├── assets/           # Primary 3D model and core textures
├── src/assets/       # Environment and background imagery
├── scripts/          # Asset processing utilities
├── .github/          # CI/CD workflows
├── index.html        # Entry point
├── main.css          # Global styles
├── script.js         # Three.js & GSAP animation logic
├── server.js         # Express server configuration
└── package.json      # Project dependencies
```

## Contribution

Contributions are welcome. Please ensure that modifications to 3D assets or animation logic are compatible with standard modern browser rendering pipelines and maintain the existing directory structure.

## License

This project is intended for educational purposes. Airbus trademarks remain the property of their respective owners.