# Blog & Content Management System

A full-stack application prepared for the Vinix Full Stack Development assignment. It includes a responsive React interface, an Express REST API, and a persistent SQLite database (powered by the pure-JavaScript `sql.js` package).

## Features
- Create, edit, preview and delete blog posts
- Draft and Published workflow with one-click status changes
- Category organisation, author metadata and content search
- Word and character counts in the writing editor
- Dashboard statistics and persistent SQLite content storage

## Technology stack
- React 18 + Vite
- Node.js + Express REST API
- SQLite persistence through `sql.js` (no separate database server required)
- Responsive CSS interface

## Requirements
- Node.js 20 or newer
- npm

## Run locally
1. Extract the project folder.
2. Open a terminal in this folder.
3. Install packages: `npm install`
4. Start the frontend and API: `npm run dev`
5. Open the Vite address printed in the terminal (normally `http://localhost:5173`).

The API runs on `http://localhost:4000`. The database file is created automatically in `server/data/` and is seeded on first launch.

## Production build
Run `npm run build`. To serve the API in production, run `npm start`; serve the generated `dist/` directory with a static host or configure Express/static hosting for the deployment environment.

## API
All endpoints are prefixed with `/api`. A health endpoint is available at `/api/health`. See `server/index.js` for the complete route contract and validation rules.

## Notes
- Seed records are demonstration data; replace them with authorized real records before deployment.
- This is a local demonstration build. Add authentication, role-based permissions, backups, HTTPS, and deployment secrets before using real student, examination, or editorial data.
