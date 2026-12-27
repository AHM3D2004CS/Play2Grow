# Play2Grow

React + Vite front-end for a kids learning and games app (Arabic / English).
Data is stored in localStorage, there is no back-end yet.

```bash
npm install
npm run dev
```


## Deploy to GitHub Pages

This project is configured for the repository URL `https://ahm3d2004cs.github.io/Play2Grow/`.

1. Push the contents of this project folder to the repository's `main` branch (keep `.github/workflows/deploy.yml`).
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment → Source**, select **GitHub Actions** (not Deploy from a branch).
4. Open the **Actions** tab and wait for **Deploy Play2Grow to GitHub Pages** to finish successfully.
5. Open `https://ahm3d2004cs.github.io/Play2Grow/`.

The app uses hash-based routes (`/#/login`, `/#/games`, etc.) so refreshes and direct navigation work on GitHub Pages.
