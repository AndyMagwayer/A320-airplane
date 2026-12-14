# A320 Airplane Showcase

An interactive 3D web application featuring an Airbus A320 model, utilizing Three.js for rendering and GSAP for scroll-based animation effects. This project serves as a lightweight demonstration of 3D web integration.

## Features

- **3D Rendering**: Renders the `assets/plane.obj` model using Three.js.
- **Animation**: Implements scroll-driven interaction via GSAP ScrollTrigger.
- **Asset Management**: Includes environment textures, skybox support, and aerial ground imagery located in `src/assets/images`.
- **Static Server**: Lightweight Express.js backend for efficient delivery of static assets.

## Technology Stack

- **Frontend**: Vanilla JavaScript, Three.js, GSAP.
- **Backend**: Node.js, Express.js.
- **Tooling**: Bun-compatible package management.

## Project Structure

```text
.
├── assets/           # Primary 3D model and core textures
├── src/assets/       # Environment images and secondary textures
├── scripts/          # Helper utilities for asset processing
├── .github/          # CI/CD and repository workflows
├── index.html        # Main entry point
├── main.css          # Application styles
├── script.js         # Core Three.js and GSAP logic
├── server.js         # Express web server configuration
└── package.json      # Dependencies and project scripts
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
   # Using Bun
   bun install
   # OR using npm
   npm install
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

## Contribution

Contributions are welcome. Please ensure that modifications to 3D assets or animation logic are verified against standard modern browser rendering pipelines. Maintain the existing directory structure when introducing new files.

## License

This project is intended for educational purposes. Airbus trademarks remain the property of their respective owners.