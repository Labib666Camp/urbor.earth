# urbor.earth

Production build of the Urbor website, served by GitHub Pages from `main` at the
repository root.

**This repository holds build output only — do not edit these files by hand.**
Source lives in [Labib666Camp/urbor-new](https://github.com/Labib666Camp/urbor-new)
(React + Vite + Tailwind).

## Deploying

```bash
npm ci && npm run build          # in the urbor-new repo
```

Then copy `dist/` over this repository's root, keeping:

- `CNAME` — owns the `urbor.earth` custom domain; removing it drops the domain.
- `404.html` — a copy of `index.html`, so client-side routes (`/solutions`,
  `/technology`, `/about`) resolve on deep links and refreshes.
- `.nojekyll` — stops Jekyll from processing the build.
