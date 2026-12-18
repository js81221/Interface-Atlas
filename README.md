# Interface Atlas — Field Edition 0.1

A static, GitHub Pages-ready UI/UX reference encyclopedia and interactive motion playground.

## What's included
- Searchable catalog with category filters and classification labels.
- Entry detail pages with behavior, use cases, trade-offs, accessibility, implementation notes, related concepts, and references.
- Browser-local saved entries.
- Interactive spring physics lab with stiffness, damping, mass, initial velocity, presets, drag interaction, and response readout.
- Responsive dark interface with light theme toggle.
- Original conceptual schematic artwork plus links to real platform and research references.

## Run locally
Because the app fetches `data/entries.json`, serve the folder over HTTP instead of opening `index.html` directly.

Python:
```bash
python -m http.server 8080
```
Then open http://localhost:8080

Or use VS Code Live Server.

## Publish with GitHub Pages
1. Create a GitHub repository (for example `interface-atlas`).
2. Upload the contents of this folder to the repository root.
3. In repository Settings → Pages, choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then Save.
5. Wait for the deployment and open the Pages URL shown in Settings → Pages.

No build step, Node installation, database, server, or API key is required.

## Add an entry
Edit `data/entries.json` and add an object using the existing schema:
- `id`, `title`, `category`, `classification`, `aliases`
- `summary`, `behavior`, `when`, `tradeoffs`
- `accessibility`, `implementation`, `related`, `sources`

Classification guide:
- Established
- Research-backed
- Platform-specific
- Experimental
- Emerging
- Anti-pattern

## Notes and limitations
- Favorites and theme preference are stored in the current browser's local storage. They are not synchronized between devices.
- External reference links require an internet connection.
- Current conceptual illustrations are intentionally schematic. Product-specific screenshots should be added only with clear provenance and appropriate rights/permissions.
- The spring playground is a simplified numerical model for learning, not a pixel-identical reproduction of Android, iOS, or any animation library.
- Google Fonts are loaded from Google Fonts; system fallback fonts are defined if unavailable.

## Project structure
```
interface-atlas/
├── index.html
├── styles.css
├── app.js
├── data/
│   └── entries.json
├── assets/
└── README.md
```
