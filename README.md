# GPX Editor

A lightweight, browser-based GPX track editor. No install, no server — open `index.html` directly or visit the GitHub Pages URL.

## Features

- **Load & export** GPX files — waypoints, metadata and extensions are preserved on export
- **Edit track points** — drag to move, click the track line to insert, Delete key or button to remove
- **Pan / Select modes** — single-click selection or rubber-band box select (Shift+drag to add to selection)
- **Undo** — up to 100 steps
- **Waypoints** — toggle visibility, hover to see names, drag to reposition, click to rename, right-click to delete
- **Map layers** — Street (OpenStreetMap), Satellite, Satellite + Labels (Esri)
- **English / Spanish UI**

## Usage

1. Open `index.html` in any modern browser
2. Click **Load GPX** and pick a `.gpx` file
3. Switch between **Pan** and **Select** modes in the toolbar
4. Edit the track, then click **Export GPX**

## Keyboard shortcuts

| Key | Action |
|-----|--------|
| `Delete` / `Backspace` | Delete selected points |
| `Esc` | Clear selection |

## GitHub Pages

Push the repo to GitHub, then go to **Settings → Pages** and set the source to the `main` branch, root folder. The editor will be available at `https://<your-username>.github.io/<repo-name>/`.

## Notes

- Wikiloc GPX waypoints contain names and coordinates but no embedded photos
- Added or moved track points will have no elevation or timestamp data
- Multiple track segments in the source file are flattened into one on export
