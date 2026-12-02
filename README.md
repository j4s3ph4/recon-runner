# Recon Runner 3D

**Self-hosted, open-source** 3D endless runner in the style of Subway Surfers, starring Tux-style penguins as a tribute to Linux. No accounts, no tracking, no ads, no build step. It is a static site you can run anywhere.

**Play:** https://j4s3ph4.github.io/recon-runner/

## Features
- Three-lane 3D runner: dodge trains, jump gifts and enemy penguins, slide under candy-cane bars, collect coins.
- **5 themes:** Christmas, Terminal, Ubuntu, Arch, Debian. Pick one on the title screen and your choice is remembered.
- **Music and sound effects** synthesized live with the Web Audio API. There are no audio files, and each theme has its own tune (Terminal is minor pentatonic, Arch is Dorian, and so on). The tempo rises with your speed. Use the speaker button to mute.
- Installable as an app on any platform, and it works offline.
- Best score is saved locally on your device.

## Controls
| Action | Keyboard | Touch |
|---|---|---|
| Change lane | Left / Right or A / D | Swipe left / right |
| Jump | Up, W or Space | Swipe up |
| Slide (or fast-fall) | Down or S | Swipe down |

## Self-hosting
It is plain static files, so any web server works. It must be served over HTTP(S), because install and offline support need it.

```
# Python
python3 -m http.server 8000

# Docker / nginx
docker run -p 8080:80 -v "$PWD":/usr/share/nginx/html:ro nginx

# GitHub Pages: Settings > Pages > Deploy from branch (main, root)
```

### Fully self-contained (no CDN)
The game loads Three.js (r128) from cdnjs. To remove that dependency:

```
curl -o three.min.js https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js
sed -i 's#https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js#three.min.js#' index.html sw.js
```

## Install as an app
- **Android, desktop Chrome and Edge:** press **INSTALL APP** on the title screen, or use the browser's install option.
- **iPhone and iPad (Safari):** Share, then Add to Home Screen.

## Project layout
| File | Purpose |
|---|---|
| `index.html` | The whole game: 3D scene, themes, audio, input |
| `manifest.webmanifest`, `icon-*.png` | App metadata and icons |
| `sw.js` | Service worker for offline use |

## Add a theme
Add an entry to the `THEMES` array in `index.html`. Each one sets colors, a music scale, a tempo and a synth waveform.

## License
MIT. See `LICENSE`. Built with [Three.js](https://threejs.org) (MIT). Tux is a tribute to the Linux mascot, created by Larry Ewing. All models are generated from primitive shapes in code.
