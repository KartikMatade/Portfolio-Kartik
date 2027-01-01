

Any static host works since `npm run build` outputs plain HTML/CSS/JS in `dist/`:
- **Vercel / Netlify**: connect your GitHub repo, build command `npm run build`,
  output directory `dist`.
- **GitHub Pages**: build locally, then push the contents of `dist/` to a
  `gh-pages` branch (or use the `gh-pages` npm package).
