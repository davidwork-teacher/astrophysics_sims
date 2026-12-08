# Physics simulations

A home page plus a folder of interactive simulations. Everything is plain HTML, CSS and JavaScript, so it runs on GitHub Pages with no build tools and no sign-in for students.

```
physics-sims/
├── index.html                  The home page (search and topic filters)
├── manifest.js                 The list of simulations. Generated: do not edit by hand
├── sims/                       Put every simulation here
│   ├── star-light-simulation.html
│   ├── ... one file per simulation
│   └── my-bigger-sim/          Or a folder with an index.html if a sim has extra files
├── scripts/build-manifest.js   Rebuilds manifest.js from the files in sims/
├── templates/sim-template.html Starting point for a new simulation (not listed on the home page)
├── .github/workflows/update-manifest.yml   Rebuilds the list automatically on GitHub
├── .nojekyll                   Tells GitHub Pages to serve the files as they are
└── package.json                Lets you run "npm run build" if you prefer
```

## Putting it on GitHub (one time)

1. Create a new repository on GitHub (public, or private if your plan supports Pages for private repositories).
2. Upload the contents of this folder, including the hidden `.github` folder and `.nojekyll`. Easiest is GitHub Desktop, or `git add . && git commit && git push`. Dragging files into the web page works too, but check that `.github` came across, because some browsers skip hidden folders.
3. In the repository go to **Settings → Pages**. Under **Build and deployment** choose **Deploy from a branch**, pick **main** and **/ (root)**, then Save. After a minute your site is at `https://YOUR-NAME.github.io/REPOSITORY-NAME/`.
4. Go to **Settings → Actions → General → Workflow permissions** and choose **Read and write permissions**. This lets the automatic list builder save its result.

## Adding a simulation

1. Save the new `.html` file in `sims/`. It must have these tags in its `<head>` (see `templates/sim-template.html`):

   | Tag | What it does |
   |---|---|
   | `<title>` | The name shown on the card |
   | `<meta name="description" content="...">` | One or two sentences on the card |
   | `<meta name="sim:topic" content="...">` | Groups simulations. Each different topic becomes a filter button |
   | `<meta name="sim:tags" content="a, b, c">` | Keywords. Searchable, and the first four are shown on the card |
   | `<meta name="sim:icon" content="🔭">` | Emoji shown on the card if there is no picture |
   | `<meta name="sim:order" content="70">` | Lower numbers come first. Leave gaps (10, 20, 30...) |
   | `<meta name="sim:level" content="A level">` | Optional |
   | `<meta name="sim:added" content="2026-12-08">` | Optional. Shows a "New" badge for 45 days |
   | `<meta name="sim:title" content="...">` | Optional. Overrides `<title>` on the card |

2. Commit and push. The GitHub Action in `.github/workflows/update-manifest.yml` notices the new file, rebuilds `manifest.js` and commits it, and the home page then lists the simulation. It takes a minute or two. You can watch it in the **Actions** tab.

To remove a simulation, delete its file. To hide one without deleting it, start its file or folder name with an underscore, for example `sims/_draft.html`.

### Optional picture for a card

Put an image with the same name beside the file: `sims/my-sim.png` (or `.jpg`, `.jpeg`, `.webp`, `.svg`). For a folder simulation use `sims/my-sim/thumbnail.png`. A wide picture of about 600 × 240 pixels works well.

### Simulations in folders

If a simulation needs extra files (images, data), make a folder `sims/my-sim/` with an `index.html` inside. The back link in that file should be `../../index.html` instead of `../index.html`.

## Without the GitHub Action

Run the builder yourself whenever you add a simulation, then commit `manifest.js`:

```
node scripts/build-manifest.js
```

You need [Node.js](https://nodejs.org) (any recent version, nothing to install beyond that). The script prints each simulation it found and warns if one has no topic or description.

## Testing on your own computer

Double-click `index.html`. It works straight from the folder because the list is loaded from `manifest.js`, not fetched. Each simulation also opens directly from the `sims` folder.

## Notes

- Simulations load one font (Atkinson Hyperlegible) from Google Fonts. Without a connection they fall back to the system font and still work.
- Every simulation has a "← All simulations" link at the top that goes back to the home page.
- If a new simulation does not appear: check it is in `sims/` (not a sub-folder without an `index.html`), that its name does not start with `_` or `.`, and that the Action finished with a green tick. A red cross usually means step 4 above was missed.
