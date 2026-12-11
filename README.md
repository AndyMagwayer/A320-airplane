# A320 Airplane 3D Experience

![A320 Cockpit Simulation](Screenshot%202023-10-01%20164837.png)

An interactive 3D Airbus A320 showcase and visual simulation rendered using Three.js, animated with GSAP ScrollTrigger, and served with a lightweight Express backend.

- **Live Showcase:** [a320-airplane-maga.netlify.app](https://a320-airplane-maga.netlify.app/)

---

## Project Overview

This application renders an Airbus A320 aircraft model in a 3D WebGL viewport. As the user scrolls through the presentation, GSAP ScrollTrigger dynamically rotates the camera and aircraft through multiple flight angles and atmospheric environment backdrops (cloud layers, sunset lighting, and aerial terrain).

---

## Features

- **3D Aircraft Rendering:** Interactive WebGL scene rendered with Three.js, supporting directional lighting, shadows, and custom `.obj` 3D geometry.
- **Scroll-Synchronized Animation:** Cinematic camera sweeps, pitch/roll motions, and perspective changes orchestrated by GSAP ScrollTrigger.
- **Dynamic Backdrops & Environments:** Layered atmospheric visuals including sunset skies, volumetric cloud vectors, and aerial terrain maps.
- **Asset Generation Tooling:** Includes a standalone Node.js utility script (`scripts/generate_plane_obj.js`) to procedurally synthesize and regenerate the aircraft Wavefront `.obj` mesh.
- **Configurable Server:** Built-in Express server with `.env` port configuration for local development and containerized deployments.

---

## Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript (ES6+ Modules)
- **3D Graphics & Animation:** [Three.js](https://threejs.org/), [GSAP](https://greensock.com/gsap/) with [ScrollTrigger](https://greensock.com/scrolltrigger/)
- **Backend:** Node.js, [Express](https://expressjs.com/) v5
- **Runtime & Package Managers:** Bun / Node.js (npm)

---

## Project Structure

```text
.env.example                     # Sample environment variables
index.html                       # Application shell and 3D canvas container
main.css                         # Layout, typography, and viewport styling
script.js                        # Three.js scene setup and GSAP animation logic
server.js                        # Express static file server
package.json                     # Dependency manifests and scripts
assets/
├── clouds.svg                   # Vector cloud overlay
├── ground.jpg                   # Aerial ground texture
├── plane.obj                    # 3D aircraft mesh geometry
└── sunset.jpg                   # Sunset skybox texture
scripts/
└── generate_plane_obj.js        # Procedural generator for plane.obj
src/assets/images/               # Aerial landscapes, clouds, and sky imagery
```

---

## Prerequisites

- **Node.js** v18.0.0 or higher, or **Bun** v1.0.0+
- A modern web browser with WebGL 1.0/2.0 hardware acceleration enabled

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/AndyMagwayer/A320-airplane.git
cd A320-airplane
```

### 2. Environment Configuration

Copy `.env.example` to create your local `.env` configuration:

```bash
cp .env.example .env
```

Configure the desired port (defaults to `3000` if unspecified):

```env
PORT=3000
```

### 3. Install Dependencies

Using **npm**:
```bash
npm install
```

Or using **Bun**:
```bash
bun install
```

### 4. Run the Development Server

Using **npm**:
```bash
npm run dev
```

Or using **Bun**:
```bash
bun run dev
```

Navigate to `http://localhost:3000` in your web browser.

---

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Runs the Express server (`server.js`) for local development |
| `npm start` | Production start command running `node server.js` |
| `npm run build` | Builds or verifies production static asset availability |
| `npm run lint` | Runs repository lint validation check |
| `node scripts/generate_plane_obj.js` | Generates a fresh `plane.obj` 3D model file in `assets/` |

---

## Contributing

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/my-feature`).
3. Commit your changes with clear, conventional messages (`git commit -m 'feat: add cockpit instrumentation'`).
4. Push to your branch (`git push origin feature/my-feature`).
5. Open a Pull Request.

---

## License

This project is available for educational and showcase purposes. Aircraft references and trademarks remain the property of Airbus and their respective copyright holders.