# Daily Wins

A simple, mobile-friendly daily task list built with HTML, CSS, and JavaScript. Add tasks, mark wins complete, remove items, and save them in your browser with `localStorage`.

## Features

- Add, complete, and remove tasks
- Clear completed tasks
- See live completion progress
- Keep tasks between page visits in the same browser
- Responsive layout for phones and desktops

## Run locally

No installation or build step is required. Open `index.html` in a browser, or start a local server:

```powershell
python -m http.server 8000
```

Then visit http://localhost:8000.

## Deployment

The site is published through GitHub Pages with GitHub Actions. Each push to `master` starts a deployment.

## Files

- `index.html`: page structure
- `styles.css`: responsive styling
- `script.js`: task behavior and browser storage
