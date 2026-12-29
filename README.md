# AI, performance, and scientific software

This Slidev presentation is based on the Artificial Intelligence for Scientific Research project report. The eleven slides include speaker notes for a ten-minute talk.

## Run locally

Use Node.js 22.12 or later.

```sh
npm ci
npm run dev
```

Open the local address printed by Slidev. Press `P` for presenter mode and speaker notes. Use the arrow keys to navigate.

To build the static presentation, run `npm run build`. The output is in `dist/`.

## Publish

The GitHub Actions workflow builds and deploys the presentation to GitHub Pages after a push to `main`. The build sets the repository name as the base path and uses hash routing.
