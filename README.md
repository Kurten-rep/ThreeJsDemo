# Three.js Virtual Museum

An interactive 3D museum room that runs in the browser, built with **Three.js** and models made in **Blender**. You orbit around the room with the keyboard, hover over the exhibits to read about them, and click on them to open a close-up view with its own lighting and sound.

> **Status:** demo from August 2024 (a single commit). The `dist/` folder is the finished site, and `npm run deploy` publishes it to the `gh-pages` branch.

---

## What's inside

| Exhibit | Close-up scene |
|---|---|
| Gold vase (Poporo Quimbaya) | `goldVaseScene.js` |
| Emerald vase (jade) | `emmeraldVaseScene.js` |
| Painting 1 (Francisco Antonio Cano) | `cuadro1Scene.js` |
| Painting 2 (Pedro Nel Gómez) | `cuadro2Scene.js` |
| Painting 3 (note on Idartes, Bogotá's arts institute) | `cuadro3Scene.js` |

The room and every exhibit are glTF models exported from Blender (`dist/Public/Models/`). The info labels are in Spanish.

### Features

- **Camera orbit with W A S D.** An on-screen key pad lights up as you press each key (`cameraControl.js`).
- **Hover labels:** a raycaster finds the object under the mouse and shows a floating HTML card with its description (`CSS2DRenderer`).
- **Click to inspect:** clicking an exhibit's marker switches to its own scene and plays a material sound (metal for the vases, wood for the paintings, a click for the light switches) through the Three.js audio API.
- **Home button** to go back to the main room.
- **Light switches:** clickable switches turn the room and display-case lights on and off.

---

## Run it locally

There is no build step. Three.js r149 loads from a CDN through an import map, so any static file server works:

```bash
cd dist
python -m http.server 8080
# open http://localhost:8080
```

Opening `index.html` straight from the file system won't work, because browsers block loading the glTF files from `file://` addresses.

## Deploy

```bash
npm install
npm run deploy      # publishes dist/ to the gh-pages branch with the gh-pages package
```

With GitHub Pages pointed at the `gh-pages` branch, the site is served at `https://kurten-rep.github.io/ThreeJsDemo/`.

## Project layout

```
dist/
  index.html            Page, import map (Three.js 0.149 from jsDelivr) and on-screen controls
  main.js               Main room: model loading, lights, raycasting, labels, click handling, audio
  cameraControl.js      W A S D camera orbit
  *Scene.js             One close-up scene per exhibit
  geometriaTextos.js    Texts for the close-up scenes
  style.css
  Public/Models/        glTF models made in Blender (room, vases, paintings)
  Public/Museum.glb
  sounds/               Click, metal and wood sound effects
package.json            Only the gh-pages deploy script
```

## Tech

Three.js (WebGLRenderer, GLTFLoader, CSS2DRenderer, Raycaster, AudioListener), Blender for modeling, vanilla JavaScript ES modules, Font Awesome icons.

## Author

**Camilo Herrera** ([@Kurten-rep](https://github.com/Kurten-rep)).
