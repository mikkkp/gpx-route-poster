[中文说明](README_CN.md)

# gpx-route-poster

A fully local, free GPX route poster maker: no login, no payment, no watermark.

| light | paper | dark | blueprint |
|---|---|---|---|
| ![](docs/theme-light.jpg) | ![](docs/theme-paper.jpg) | ![](docs/theme-dark.jpg) | ![](docs/theme-blueprint.jpg) |

The screenshots use the fictional sample route `samples/beijing-fictional-ride.gpx`.

## Features

- Upload GPX; overlay multiple tracks with optional colours.
- Vector basemaps (MapLibre + OpenFreeMap): five map styles plus four grid-only styles. Drag and zoom the map.
- Place and road labels, toggleable, with Chinese, local-language or English options.
- Three layouts (bar, centered, classic); every text field (title, subtitle, date, location and stats) is editable and hideable.
- Elevation profile with adjustable smoothing.
- Export 300 DPI PNG or PDF, 30×40 to 50×70 cm (up to 5906×8268 px), portrait or landscape. The basemap zoom increases automatically on export.

## Usage

- macOS: double-click `start.command`. Terminal (Linux/macOS): `./start.sh`. Requires `python3`.
- The script starts `python3 -m http.server` bound to 127.0.0.1 and opens your browser.
- Optional headless export:
  ```
  cd tools && npm install
  node export.js out.png '{"size":"50x70","style":"浅灰 Light","layout":"bar","title":"My Ride"}' ../samples/sample-loop-a.gpx
  ```
  Needs a local Chrome; set `CHROME=/path/to/chrome` if needed.

## Known limitations

- Basemaps need internet access and depend on OpenFreeMap availability. Grid styles work offline.
- Large exports are memory- and GPU-heavy; low-end machines may be slow or fail. Canvas is limited to about 8192 px, so the map is slightly upscaled beyond that.
- PDF embeds a JPEG raster, not vectors.
- GPX only: no FIT/TCX and no fitness-platform integration.
- The route is drawn above labels and may cover some road names.
- The CJK font is a GB2312 subset; rare characters fall back to a system font.

## License

MIT (c) 2026 Paul Lv. Third-party components: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
