# knocking

**Three knocks** is a playtest prototype of a memory mystery for phones. You look around one frozen instant by moving the phone.

## Playing

Open the hosted page in Safari or Chrome on a phone. Lock screen rotation, turn the sound on, and allow motion access if asked. Dragging works too, for example on a computer.

## Development

The whole game is `index.html`: plain WebGL2 and Web Audio, with no libraries and no build step. Two web fonts load from Google Fonts.

- Start with [AGENTS.md](AGENTS.md), [DESIGN.md](DESIGN.md), [GAME.md](GAME.md) and [ARCHITECTURE.md](ARCHITECTURE.md).
- [STORY.md](STORY.md) is the whole story. **It spoils everything.**
- Scenes, clues, links between memories and hints are near the top of the script. **The code comments contain the full solution.**
- The motion sensor needs https, so opening the file directly only gives drag controls.
- In the browser console, `game.look(yaw, pitch)` and `game.tune(degrees)` move the view. `game.state` holds the progress.

## Hosting

GitHub Pages: Settings, Pages, Deploy from a branch, `main`, `/ (root)`. On a free GitHub plan the repository must be public.
