# Photo Helix

A personal homepage that is just your photos, wound into a slowly turning 3D helix. Scroll, drag or swipe to spin it; it coasts and settles back to its idle drift. Click a photo and it grows out of the helix into a full-screen viewer.

It's plain HTML, CSS and JavaScript, with no build step and no dependencies apart from one Google Font. The photos here are generated placeholders (soft horizon scenes), not real pictures.

## What it does

- **The helix**: a pool of cards placed along a spiral and recycled as it turns, so hundreds of photos cost the same as a few dozen. On desktop, the card under the cursor lifts out toward you.
- **Motion**: wheel, trackpad, drag and touch all feed the same velocity, with coasting and a speed cap. It honours `prefers-reduced-motion` (no idle drift).
- **Portrait or landscape**: the pill at the bottom switches which set of photos is on the wall. Each photo is sorted by its own width and height.
- **Viewer**: opening a photo zooms it from its card. Arrows, the keyboard and swipes move between photos; Escape or a click closes it. The viewer loads the full-size image and falls back to the wall-sized one.
- **Light and dark themes**, stored in `localStorage.theme`, following the system setting until you pick one.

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
- When you replace photos, bump `PHOTO_REV` in `helix.js` so browsers fetch the new files, and bump the `?v=` on `helix.css` and `helix.js` in `index.html` when you change those.
- `scripts/placeholders.py` (needs Pillow) regenerates the placeholder set and `wall.json`. It's also a starting point for a script that resizes your own photos.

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

`site/_headers` makes the page revalidate on every load and caches photos for a day.

## License

MIT. See [LICENSE](LICENSE).
