# Tower Siege — C29

A p5.js and Matter.js tower siege exercise. Drag the polygon projectile with the mouse and release it to knock blocks off their stands. Reload the page to reset the simulation.

## Preview locally

From the repository root, start a static HTTP server with Python 3 and open <http://localhost:8000> in a browser.

```sh
python -m http.server 8000
```

Restore these missing local script references before previewing: `libraries/p5.js`, `libraries/p5.dom.min.js`, `libraries/p5.sound.min.js`, `libraries/matter.js`, `libraries/p5.play.js`, `js/Ground.js`, `js/Stand.js`, `js/Block.js`, `js/SlingShot.js`.

## Source guide

- [Block.js](Block.js)
- [Ground.js](Ground.js)
- [SlingShot.js](SlingShot.js)
- [Stand.js](Stand.js)
- [index.html](index.html)
- [sketch.js](sketch.js)
- [style.css](style.css)

The repository also includes artwork, models, or audio loaded by the scene. Keep assets at their checked-in paths when serving the project.
