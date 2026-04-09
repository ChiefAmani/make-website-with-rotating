# TECHNICAL_SPEC.md

## Project Name
Website with Rotating Earth

## File Tree
```
.
|-- index.html
|-- js/
|   |-- three.min.js
|   |-- OrbitControls.js
|-- assets/
|   |-- earth_texture.jpg
|   |-- clouds_texture.png
|   |-- starfield.jpg
```

## Tech Stack
- HTML5
- JavaScript (ES6)
- Three.js (version 0.164.1)

## API Endpoint Signatures
N/A (Client-side only)

## Dependency List
- Three.js library (via CDN: https://cdn.jsdelivr.net/npm/three@0.164.1/build/three.min.js)
- Three.js OrbitControls (via CDN: https://cdn.jsdelivr.net/npm/three@0.164.1/examples/js/controls/OrbitControls.js)

## Feature Requirements

### 1. Rotating 3D Earth
- A 3D sphere representing the Earth will be rendered.
- The Earth will have a texture applied to it.
- Clouds will be rendered as a separate, slightly larger sphere with a transparent texture, rotating independently or at a different speed.
- A starfield background will be rendered to simulate space.
- The Earth and clouds will have a continuous rotation animation.

### 2. Drag-to-Rotate Interaction
- Users will be able to click and drag on the Earth to rotate their view of the 3D scene.
- This functionality will be implemented using Three.js OrbitControls.

### 3. Assets
- `earth_texture.jpg`: High-resolution texture for the Earth's surface.
- `clouds_texture.png`: Transparent texture for clouds.
- `starfield.jpg`: Texture for the starry background.
