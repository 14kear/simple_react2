# React Hello World

Minimal React project on Vite, copied from `14kear/simple_react_landing` and prepared for deployment to a different GitHub repository with the standard GitHub Pages flow.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

The production files are generated in `dist/`.

## Deploy to GitHub Pages

This project is configured for deployment without GitHub Actions.

1. Create or use a separate GitHub repository for this project.
2. Push this code to that repository.
3. Install dependencies:

```bash
npm install
```

4. Publish the site:

```bash
npm run deploy
```

This command builds the app and pushes the contents of `dist/` to the `gh-pages` branch.

5. In GitHub open `Settings -> Pages`.
6. In `Source`, select `Deploy from a branch`.
7. Choose the `gh-pages` branch and the `/ (root)` folder.

## Routing

The app uses `HashRouter`, so client-side routes work on GitHub Pages without extra server configuration.
