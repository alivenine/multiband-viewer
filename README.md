# Multiband Viewer

Compare multiband images of paintings (visible, IR, UV, X-ray, false colour) side by side. Zoom or pan one image
and every band moves to the same spot. Add numbered points, notes, arrows, boxes and text for presentations.

Everything runs on your computer. Images are never uploaded.

## Download
- **Web:** https://multiview.alivenine.fyi, nothing to install.
- **macOS and Windows:** [Releases](https://github.com/alivenine/multiband-viewer/releases) (`.dmg` for Intel and
  Apple silicon, `.exe` or `.msi` for Windows).
- The apps aren't code-signed. **Mac:** if the first open is blocked, go to **System Settings → Privacy & Security →
  Open Anyway**. **Windows:** if SmartScreen warns you, click **More info → Run anyway**.

## Quick start
1. **Open:** drag images or a whole folder onto the window, or click **Open images**.
2. **Align:** click **Auto-align all**, then check with **Compare** (`C`).
3. **Mark up:** pick Point, Text, Arrow, Box, Circle or Pen and click or drag on any image.
4. **Export:** **File → Export PNG** saves the view; **File → Save project** keeps your work.

Press `?` in the app to see this guide. Version history is on the [Releases](https://github.com/alivenine/multiband-viewer/releases) page.

## Opening images
- TIFF (8, 16 or 32-bit float, gray or RGB, any common compression, tiled, BigTIFF), JPEG, PNG and WebP.
  16-bit and float images are stretched automatically. Use TIFF for files over about 500 MP.
- A band saved in several formats (`IR.tif` and `IR.jpg`) opens once: TIFF first, then PNG, WebP, JPEG.
- Large files become a tile pyramid on your disk, so gigapixel TIFFs open with little memory and reopen instantly.
  A 1.8 GB TIFF imports in about 15 s on an M-series Mac. Manage the cache under **Local cache** in the sidebar.
- **Auto layout** picks the grid that shows each image largest. Each panel has a menu to choose its image.

## Viewing and markup
- The **Navigator** shows the whole reference; click or drag it to move. A crosshair marks your cursor in every band.
- Each image card has brightness, contrast and invert. They change only the display.
- Notes for numbered points go in the sidebar; tick **show on image** to print them on the image.
- **View → Show RGB values** shows 8-bit display values (within ±1 of the file, up to ±5 on fine texture).
  For 16-bit files, these are values after the auto-stretch.
- **View → Appearance:** System, Light or Dark.

## Alignment
The visible-light image becomes the **reference**, found by name (`visible`, `vis`, `white`, `D65`, `RGB`, `color`).
Change it with **More… → Set reference** on an image card.

- **Auto-align all:** fast and accurate (below 0.3 px on test data). Works across IR, UV and visible.
- **Precise align:** slower, for bands that look very different, such as IR transmission.
- **Manual align:** click 2 or more matching points, far apart, then **Apply**.
- **Orientation:** portrait, landscape and upside-down bands are turned automatically.
  **More… → Rotate 90°** turns one by hand.
- **Verified ✓** means about a thousand small patches agree. A band that can't be verified against the reference is
  aligned through a similar band (IRT through IR) and shows **Aligned via …**.
- **Undo align** (in **More…**) or **↶ Revert** (all images) restores the previous alignment.
- **Compare** (`C`): **Swipe**, **Flicker** or **Difference** against the reference.

## Shortcuts
| Key | Action | Key | Action |
|---|---|---|---|
| `V` `N` `T` `A` `R` `E` `P` | Select, Point, Text, Arrow, Box, Circle, Pen | `C` | Cycle Compare |
| `0` / `1` | Fit / actual pixels | `I` | RGB values under the cursor |
| `Space` or right-drag | Pan | `F` | Presentation mode |
| `Del` | Delete selection | `⌘/Ctrl+Z` | Undo |
| `⌘/Ctrl+S` | Save project | `?` | Quick guide |

## Privacy
No image data leaves your computer. The web version is static files, and its Content-Security-Policy blocks
any upload. Project files and exports are saved only where you choose.

## Develop
```bash
npm install
npm run dev          # web app at http://localhost:5173
npm run tauri dev    # desktop app (needs Rust: https://rustup.rs)
npm run tauri build  # installer for this OS
npm run deploy       # publish the web app to Cloudflare Pages
```
- Pushing a `v*` tag builds the macOS and Windows installers on GitHub and attaches them to a release.
- On a Windows PC, `BUILD-WINDOWS.bat` installs the tools and builds the installers, including a portable `.exe`.
- To host your own copy, serve `dist/` from any static host with the headers in `public/_headers`.
  Cloudflare Pages' free plan works.
- `node bench/run.mjs <folder>` measures alignment accuracy.
- The web version needs `https://` or `localhost` for the disk cache; otherwise tiles stay in memory.

## License
MIT, see [LICENSE](LICENSE).
