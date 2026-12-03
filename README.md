# Photo Helix

A personal homepage that is just your photos, wound into a slowly turning 3D helix. Scroll, drag or swipe to spin it; it coasts and settles back to its idle drift. Click a photo and it grows out of the helix into a full-screen viewer.

It's plain HTML, CSS and JavaScript, with no build step and no dependencies apart from one Google Font. The photos here are generated placeholders (soft horizon scenes), not real pictures.

![The helix in light mode](docs/light.jpg)

| Dark mode | An open photo |
| --- | --- |
| ![The helix in dark mode](docs/dark.jpg) | ![A photo opened in the full-screen viewer](docs/viewer.jpg) |

| Landscape photos | Phone |
| --- | --- |
| ![The helix showing landscape photos](docs/landscape.jpg) | ![The helix on a phone](docs/phone.jpg) |

## What it does

- **The helix**: a pool of cards placed along a spiral and recycled as it turns, so hundreds of photos cost the same as a few dozen. On desktop, the card under the cursor lifts out toward you.
- **Motion**: wheel, trackpad, drag and touch all feed the same velocity, with coasting and a speed cap. It honours `prefers-reduced-motion` (no idle drift).
- **Portrait or landscape**: the pill at the bottom switches which set of photos is on the wall. Each photo is sorted by its own width and height.
- **Viewer**: opening a photo zooms it from its card. Arrows, the keyboard and swipes move between photos; Escape or a click closes it. The viewer loads the full-size image and falls back to the wall-sized one.
- **Light and dark themes**, stored in `localStorage.theme`, following the system setting until you pick one.

## Your photos

1. **Pick them.** 40 to 250 photos is the sweet spot. Have at least 15 portrait and 15 landscape shots, since the bottom pill shows one shape at a time.
2. **Put them in one folder**, for example `~/Pictures/helix`.
   - From Apple Photos, select them and use File › Export.
   - From Google Photos, download them.
   - iPhone `.HEIC` files are fine.
   - The wall follows the folder's name order, so rename files (`01-…`, `02-…`) to choose the order.
3. **Run the script** (or ask Claude to run it for you, below):

   ```sh
   pip install Pillow pillow-heif
   python3 scripts/add_photos.py ~/Pictures/helix
   ```

   It replaces the placeholders with your photos, turned upright, resized to an 800px wall copy and a 2000px full copy, and rebuilds `site/photos/wall.json`.

4. **Bump `PHOTO_REV`** at the top of `site/helix.js` so browsers fetch the new files.

**Privacy:** photos straight off a phone carry their GPS location. The script saves fresh JPEGs with no metadata, so the location is gone. If you add photos any other way, strip it yourself. Remember that everything in `site/photos/` is public once deployed, and so is the repo if you push it to a public GitHub repo.

## Build it with Claude

You don't need to write any code. Here are three ways, from least to most effort.

### 1. Claude Code with this repo (recommended)

Install [Claude Code](https://claude.com/claude-code), clone this repo, open a terminal in it, run `claude` and paste:

> This repo is a photo helix homepage. My photos are in `~/Pictures/helix`. Replace the placeholder photos with mine using `scripts/add_photos.py` (install what it needs), bump `PHOTO_REV` in `site/helix.js`, then run the site locally so I can look at it. Change the page title to "<your name>" and point the top-right "Projects" link to <your link>.

Then, once you like it:

> Deploy this to Cloudflare Pages and walk me through anything I need to click, like logging in and connecting my domain <yourdomain.com>.

Claude Code can see your folder, so this is the easiest way to use lots of photos.

### 2. Claude on the web, with your photos uploaded

At [claude.ai](https://claude.ai), attach a handful of photos to a message (about 20 per message works well) and paste:

> Build me a single-page personal homepage as an HTML artifact. It shows these photos as cards on a slowly turning 3D helix that drifts on its own. Wheel, drag and swipe spin it with momentum, and it settles back to the drift. Hovering lifts the card under the cursor. Clicking opens the photo full-screen, growing out of its card, with arrow keys, buttons and swipe to move between photos and Escape or a click to close. Add a light/dark toggle at the top centre and a portrait/landscape toggle at the bottom centre that switches which photos are on the wall. Use Montserrat, minimal chrome, and honour prefers-reduced-motion.

Follow up with things like *"slower drift"*, *"tighter spiral"*, *"bigger cards on phones"* or *"put my name top-left"*. When you're happy, ask *"turn this into a folder I can host: index.html, a css file, a js file and a photos folder with a wall.json list"*, then deploy it as in Deploy below.

Uploads in chat work for a preview but get heavy past a few dozen photos. For your full set, use the Claude Code route, or put your photos in this repo with the script.

### 3. From scratch with Claude Code

In an empty folder, run `claude` and paste the prompt from option 2, adding at the start:

> Build this as plain HTML, CSS and JS (no build step) in `site/`, reading the photo list from `site/photos/wall.json` with `src`, `w` and `h` for each. Write a script that fills `site/photos/` from my folder `~/Pictures/helix`: resize, rotate upright, strip GPS and other metadata. Run it, then serve the site so I can see it.

Expect two or three rounds of *"that feels too fast / too dense / too small on my phone"* to get the motion right.

## Make it yours

| What | Where |
| --- | --- |
| Wall-sized photos, about 800px on the long side | `site/photos/wall/` |
| Full-size photos with the same file names | `site/photos/images/` |
| The photo list (`src`, `w`, `h` of each wall image) | `site/photos/wall.json` |
| Page title and the top-right link | `site/index.html` |
| Colours, card sizes, pills | `site/helix.css` |
| Speed, coasting, pool size | constants at the top of `site/helix.js` |

Notes:

- `wall.json` is a list like `[{ "src": "/photos/wall/001.jpg", "w": 600, "h": 800 }]`. The viewer swaps `/photos/wall/` for `/photos/images/` to find the full-size file.
- When you replace photos, bump `PHOTO_REV` in `helix.js` so browsers fetch the new files. When you change `helix.css` or `helix.js`, bump the `?v=` on them in `index.html`.
- `scripts/placeholders.py` regenerates the placeholder set.

## Run it

```sh
python3 -m http.server 8000 -d site
```

Then open <http://localhost:8000/>. The page fetches `/photos/wall.json` with a root-relative path, so serve `site/` as the web root (opening the file directly won't work).

## Deploy

Any static host will do. On Cloudflare Pages:

```sh
npx wrangler pages deploy site --project-name <your-project>
```

If wrangler won't create a new project, create an empty Pages project with that name in the Cloudflare dashboard first. Netlify, Vercel and GitHub Pages also work: publish the `site/` folder.

`site/_headers` makes the page revalidate on every load and caches photos for a day.

## License

MIT. See [LICENSE](LICENSE).
