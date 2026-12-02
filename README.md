# Recon Runner 3D: Christmas Edition

A 3D endless runner in the style of Subway Surfers, starring Santa-hatted penguins as a tribute to Linux and Tux. Built with Three.js in a single HTML file, and installable as an app on any device.

**Play:** https://j4s3ph4.github.io/recon-runner/

## Gameplay
- Run down three snowy lanes and collect ornaments.
- Dodge the Christmas trains.
- Jump over gift boxes and enemy penguins.
- Slide under candy-cane bars.
- Speed ramps up the longer you survive. Your best score is saved on your device.

## Controls
| Action | Keyboard | Touch |
|---|---|---|
| Change lane | Left / Right or A / D | Swipe left / right |
| Jump | Up, W or Space | Swipe up |
| Slide (or fast-fall) | Down or S | Swipe down |

## Install (works offline)
Open the play link, then:
- **Android / Chrome / Edge / desktop:** tap **INSTALL APP** on the title screen, or use the browser's install option.
- **iPhone / iPad (Safari):** Share, then Add to Home Screen.

## Run locally
Serve the folder over HTTP (needed for install and offline support):

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Files
- `index.html`: the whole game
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: app install and offline support

## Credits
Made with [Three.js](https://threejs.org) (MIT). Tux is a tribute to the Linux mascot, created by Larry Ewing. All game models are built from primitive shapes in code.
