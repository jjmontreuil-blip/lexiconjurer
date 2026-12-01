# Word Dungeon

**Version 0.4** · A small, browser-based RPG dungeon mapping tool.

One character per square. Let the words build the dungeon. A corridor can be eight squares spelling `CORRIDOR`, and a nine-square room can spell `2VAMPIRES` across three rows. Colors identify rooms, paths and irregular shapes; optional DM annotations add details without expanding the geography.

## Features

- Resizable character grid (up to 80 × 80), horizontal and vertical typing, multiline paste, undo and redo.
- Preset and custom cell colors; paint cells without changing their characters.
- Select connected color segments or individual cells, select multiple segments, drag or nudge them, rotate and mirror their shapes while retaining readable letter order. Collision protection prevents overwriting other cells.
- DM notes attached to selected cells, which follow the cells when they move or transform.
- Player view and separate player-safe JSON export with annotations removed.
- Save and open full JSON maps; import and export plain-text maps (text does not retain colors or notes).

## Run locally

Extract the package and open `index.html` in a modern browser. Keep `styles.css` and `app.js` beside it. No installation, dependencies, build step or server is required. If your browser restricts clipboard access on local files, use the text export instead or serve the files locally.

Optional local development server, from this directory, if Python is installed:

```sh
python -m http.server 8000
```

Open `http://localhost:8000/`.

## Publish on GitHub Pages

1. Create a repository, for example `word-dungeon`. A public repository works with GitHub Free.
2. Upload the **contents** of this directory to the root of the repository's `main` branch. Include `index.html`, `styles.css`, `app.js`, `README.md`, and the empty `.nojekyll` file. If your upload interface omits hidden files, create `.nojekyll` directly in the repository.
3. Commit the files.
4. Open the repository's **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, and click **Save**.
6. After deployment succeeds, use the URL shown in Pages settings. A typical project URL is `https://YOUR-USERNAME.github.io/word-dungeon/`.

Official documentation: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Using the editor

Click a square and type. Choose Across or Down to change typing direction. Choose a palette color for new letters, or use Paint existing cells to recolor cells. In Select / move mode, click a segment to add it to or remove it from the selection; drag a selected cell to move all selected cells. Use the rotation and flip buttons to change the arrangement. Choose individual cells for finer control. Select cells and choose Add note to selection to annotate them.

**Save color map** downloads a JSON file containing the map, colors and notes. Open that file later to continue editing. Changes are not automatically saved to disk or to GitHub; download your map before closing or refreshing the page. Player view is a presentation mode, not an access-control mechanism. To share a map without secret notes, use **Save player copy** and share only the resulting player JSON file, not your original DM map. The example notes included in the program are fictional demo content.

The application runs client-side without accounts, analytics or network services. Publishing the app does not publish maps you create with it. Do not commit your private map JSON files to a public repository.

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | Interface and controls |
| `styles.css` | Layout, colors, cell and selection styles |
| `app.js` | Grid state, editing, transformations, annotations, history and file import/export |
| `.nojekyll` | Serve the static site without Jekyll processing |
| `.gitignore` | Ignore common OS-generated files |

This package separates the existing v0.4 HTML, CSS and JavaScript for easier maintenance, while retaining the current editor behavior and map format. It does not implement a playable RPG, combat or word magic. No software license has been selected; the repository owner can choose one before inviting reuse or contributions.
