# Workflow Diagrammer

A single-file, no-build web app for sketching dev/app workflows. Build a flowchart or a use-case diagram by adding steps/actors through dropdowns and checkboxes — no syntax to learn — and export the result as SVG or PNG.

**[Live demo →](#)** *(replace with your GitHub Pages URL once deployed — see below)*

## Features
- **Flowchart builder** — add steps (Start / Process / Decision / End), connect them with dropdowns, label decision branches.
- **Use case diagram builder** — add actors and use cases, tick checkboxes to associate them.
- Auto-layout, including loop-back connections routed around the side instead of crossing through other shapes.
- Export to SVG or PNG.
- Zero dependencies, zero build step — it's one `index.html` file.

## Run locally
Just open `index.html` in a browser. That's it — no npm install, no server required.

## Deploy to GitHub Pages
1. Create a new repository on GitHub (e.g. `workflow-diagrammer`).
2. Push these files to the repo's default branch:
   ```bash
   git init
   git add index.html README.md
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. On GitHub, go to **Settings → Pages**.
4. Under "Build and deployment", set **Source** to "Deploy from a branch", pick branch `main` and folder `/ (root)`, then **Save**.
5. Wait a minute, then your app is live at:
   ```
   https://<your-username>.github.io/<your-repo>/
   ```

No GitHub Actions or build config needed since there's nothing to compile.

## License
MIT — do whatever you want with it.
