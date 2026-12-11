# A320 Airplane Project

![A320 Cockpit Simulation](Screenshot%202023-10-01%20164837.png)

An interactive 3D A320 airplane showcase and simulation built with Three.js, GSAP ScrollTrigger, and an Express backend.

- **Online Demo:** [a320-airplane-maga.netlify.app](https://a320-airplane-maga.netlify.app/)
- **Tech Stack:** HTML5, CSS3, JavaScript (ES Modules), Three.js, GSAP, Express

---

## Project Overview

This project provides an immersive 3D visualization and interactive experience of an Airbus A320 aircraft. Utilizing modern web technologies and 3D rendering capabilities, it delivers a smooth interactive showcase featuring dynamic lighting, environment textures, and animated 3D assets.

---

## Features

- **Interactive 3D Render:** Powered by Three.js with custom 3D models (`.obj` assets).
- **Scroll-Driven Animations:** Utilizes GSAP ScrollTrigger for cinematic camera movements and transitions.
- **Asset Management:** Custom skyboxes, ground textures, and atmospheric environment elements.
- **Lightweight Backend:** Express server setup to serve static files and run local development seamlessly.

---

## Project Structure

```
A320-airplane/
├── index.html            # Main entry point for the web application
├── script.js             # Core client-side Three.js and animation logic
├── main.css              # Application styling and layout rules
├── server.js             # Express server for local hosting
├── package.json          # Project metadata and dependencies
├── assets/               # 3D models (.obj), textures, and background images
├── src/                  # Source assets, imagery, and modular files
└── scripts/              # Utility and build/generation scripts
```

---

## Prerequisites

- [Bun](https://bun.sh/) or [Node.js](https://nodejs.org/) (v18+ recommended)
- A modern web browser with WebGL support

---

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/AndyMagwayer/A320-airplane.git
   cd A320-airplane
   ```

2. **Install dependencies:**
   ```bash
   bun install
   # or using npm:
   npm install
   ```

---

## Running & Development

To start the local development server:

```bash
bun run dev
# or
node server.js
```

Open your browser and navigate to `http://localhost:3000` (or the port specified by your environment).

---

## Contribution Guidelines

Contributions, bug reports, and feature requests are welcome! Please feel free to open an issue or submit a pull request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'feat: Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## License

Created for educational and showcase purposes. All Airbus trademarks and related assets remain property of their respective owners.
