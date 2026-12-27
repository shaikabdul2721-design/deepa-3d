# DEEPA — The Festival of Lights

A browser-based 3D Diwali adventure built with Three.js. Explore a stylized Indian village at night, collect eight glowing fire crystals, and use them to light eight diyas before the six-minute festival clock runs out.

## Run locally
Open `index.html` in a modern browser with an internet connection. Three.js is loaded as an ES module from jsDelivr and Cinzel/DM Sans fonts are loaded from Google Fonts.

For local testing, run a static server in this folder:
```bash
python -m http.server 8000
```
Then visit http://localhost:8000.

## Controls
- WASD / Arrow keys: move
- Shift: sprint
- E or Space: interact with a nearby crystal or diya
- Mobile: on-screen directional pad and LIGHT DIYAS button

## Gameplay
1. Explore the village and collect eight floating fire crystals.
2. Approach an unlit diya and press E (or tap LIGHT DIYAS).
3. Each diya uses one crystal. Light all eight before the timer reaches zero.
4. Restore the festival and see the completion screen.

## Technology
HTML5, CSS3, JavaScript ES modules, Three.js 0.160.0, procedural geometry/materials, WebGL renderer, point/directional/hemisphere lighting, fog, tone mapping, and responsive touch controls.

## Project structure
```
DEEPA_3D_Festival_Game/
├── index.html
├── README.md
└── LICENSE
```

## Visual concept and implementation
A warm, stylized Indian village at night with colorful homes, rangoli-inspired doorstep details, a central temple pavilion, festival lanterns, pennants, trees, a star field, glowing fire crystals, and diyas. Scene assets are generated procedurally in JavaScript; no external 3D model downloads are needed.

## Credits
- Three.js: https://threejs.org/ (MIT License)
- CDN: https://www.jsdelivr.com/package/npm/three
- Google Fonts: Cinzel and DM Sans
- Original game concept, gameplay logic, procedural scene, and UI: DEEPA project

## License
MIT. See `LICENSE`.
