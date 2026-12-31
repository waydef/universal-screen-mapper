# universal-screen-mapper

a web tool for mapping screen cracks, dead pixels and matrix defects. trace the damage on a canvas, get the outline in the real pixels of your screen, export it as json or csv.

open it: https://waydef.github.io/universal-screen-mapper/ (the interface is in russian)

![a traced crack in the corner of a 1920x1080 screen](docs/screenshot.webp)

## features

- resolution options: presets for 16:9 monitors, ultrawides (21:9, 32:9), and common phone screens, plus custom aspect inputs.
- 1:1 coordinate mapping: translates canvas clicks to actual screen pixels, keeping coordinates accurate regardless of browser window size. full screen mode reads the real matrix size (css size times `devicePixelRatio`) and gives your chosen resolution back when you leave it. changing the resolution moves the points you already placed.
- snap to close: closes the drawing path automatically when clicking within 16 pixels of the start point.
- export formats: copy coordinates to clipboard as a json array or download as csv.
- client side only: built with plain css and vanilla javascript. no external libraries and no requests to other sites, works offline. the two fonts (space grotesk, share tech mono) are in `fonts/` with their open font licenses.

## how to run

download the repository and open index.html in any modern web browser. no setup or local server needed.

the coordinate helpers have a small node test: `node --test test/*.test.js`. github runs it on every push.

## кратко на русском

веб-инструмент для разметки трещин, битых пикселей и дефектов матрицы. обводишь повреждение мышкой, получаешь контур в реальных пикселях своего экрана и сохраняешь его в json или csv. работает без установки и без интернета, если скачать репозиторий.
