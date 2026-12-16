# COSMOS 3D PRO

An interactive solar-system and galaxy explorer built with React, TypeScript, Vite, and Three.js.

## What it includes

- A 3D space-exploration experience with selectable celestial targets.
- Planet and deep-space imagery, with NASA-hosted media sources where available.
- A guided voyage view with target details and orbital/scene controls.
- A searchable target catalogue with bookmarks.
- A contextual Cosmos AI mission-control panel.
- A multimedia lightbox for viewing target imagery.

## Requirements

- Node.js 20 or newer (Node.js 18+ may work, but CI is verified on Node 20).
- npm.
- Internet access for remotely hosted NASA imagery.

## Run locally

From the repository root:

```bash
cd cosmos-3d
npm ci
npm run dev
```

Vite prints the local development URL in the terminal (normally http://localhost:5173).

## Production build

```bash
cd cosmos-3d
npm run build
npm run preview
```

The production output is written to `cosmos-3d/dist/`.

## Automated verification

GitHub Actions runs the locked dependency installation (`npm ci`) and production build (`npm run build`) for pushes to `main` and `chore/**`, and for pull requests targeting `main`. The workflow is defined in `.github/workflows/ci.yml`.

## Project structure

```text
cosmos-3d/
├── src/
│   ├── App.tsx       # Main explorer experience and 3D scene
│   ├── index.css     # Global styles and Tailwind layers
│   └── main.tsx      # React application entry point
├── index.html
├── package.json
├── package-lock.json
└── vite.config.ts
```

## Notes

- Planet and mission imagery may depend on NASA image services and their availability.
- The application is an educational exploration experience; scientific values and media should be checked against their cited source before being used for research.
