# Roomify

Roomify is a web app that turns a 2D floor plan into an AI-generated 3D visualization. You sign in, upload a floor plan image, and the app renders a 3D-style view of it. A before/after slider lets you compare the original plan with the result.

## Credit

This project is based on **Adrian Hajdin's Roomify tutorial** from the **JavaScript Mastery** YouTube channel. The original code is open source:

- Original repository: https://github.com/adrianhajdin/roomify

All credit for the original app design and code goes to Adrian Hajdin and JavaScript Mastery. Please see the original repository for its license terms.

### What this repository adds
I am following the tutorial to learn how it is built, and I plan to rebuild and extend it myself.

Changes made so far:

- Added the Vercel preset (`@vercel/react-router`) so the app can be deployed on Vercel.
- Updated the Gemini image model name in `lib/ai.action.ts`, because the preview model ID used in the tutorial is no longer available on Puter.
- Wrote this README.

## Tech stack

- React 19 and React Router v7 (framework mode, server-side rendering)
- TypeScript and Vite
- Tailwind CSS v4
- Puter.js for sign-in, project storage (through a Puter worker) and AI image generation
- `react-compare-slider` for the before/after comparison
- Deployed on Vercel

## Getting started

### Prerequisites

- Node.js (a recent LTS version)
- A free account at [puter.com](https://puter.com)

### 1. Install dependencies

```bash
npm install
```

### 2. Deploy the Puter worker

Project data is saved through a small worker that runs on Puter.

1. Log in at puter.com.
2. Upload `lib/puter.worker.js` to your Puter account.
3. Right-click the file and choose **Publish as Worker**, pick a name, and publish.
4. Copy the worker URL (it ends in `.puter.work`).

### 3. Set the environment variable

Create a `.env` file in the project root:

```bash
VITE_PUTER_WORKER_URL="https://your-worker-name.puter.work"
```

Use your own worker URL, with no trailing slash.

### 4. Run the app

```bash
npm run dev
```

Open http://localhost:5173, click **Log In** (allow the Puter popup), and upload a floor plan.

### Production build

```bash
npm run build
npm start
```

## Deploying to Vercel

1. Push this repository to GitHub.
2. Import it as a new project on Vercel.
3. Add `VITE_PUTER_WORKER_URL` under **Environment Variables** before the first deploy.
4. Deploy.

## Project structure

```
app/            Routes and root layout (home page, visualizer page)
components/     Navbar, Upload and shared UI components
lib/            Puter actions, AI generation, hosting helpers and the Puter worker
public/         Static assets
```

## Status and notes

- Sign-in, uploading and saving projects work.
- AI rendering depends on Puter's current image model names and your Puter account's credits.
- Further changes of my own will be added in later commits.