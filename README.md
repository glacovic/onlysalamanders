# Only salamanders
## Your damp little corner of the internet for all things salamander.
- Salamander info online is scattered across dry scientific sites, so most people either give up or confuse salamanders with lizards (they’re amphibians, not reptiles!). 
- There’s no fun, beginner-friendly place to learn about them, but now here's the perfect website for exactly that. 
- Whether you visit as a student, amphibian lover, or just as somebody curious about salamanders, this is the best place to find what you desire.

## Deploying to GitHub Pages

This project is built with Vite, so GitHub Pages must serve the generated `dist`
folder rather than the source files. The workflow in `.github/workflows/deploy.yml`
builds and deploys the site whenever changes are pushed to `main`.

In the repository settings, open **Pages** and set the source to **GitHub Actions**.
After the workflow finishes, the site will be available at
`https://glacovic.github.io/onlysalamanders/`. Routes use URL hashes so refreshing
an information page works on GitHub Pages too.

