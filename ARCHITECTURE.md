# Architecture

Spoilers in the examples.

Everything is in `index.html`: styles, markup and one script. It uses WebGL2 and Web Audio directly. The only things loaded from outside are two Google Fonts. There is no build step.

## The script, in order

| Section | Contents |
|---|---|
| Story data | `TIME`, `SCENES`, `LINKS`, `LOCK`, `CLUES`, `HINTS`, and `state` |
| Geometry | Primitives, props, people, and the builders `hallway()` and `dinner()` |
| Renderer | Shaders and `initGL()` |
| Looking around | Drag, keyboard and motion input |
| Tuning | Which views to show, scene changes, the turning interface |
| Sound | Instruments and `score()` |
| Main loop | `frame()`, `draw()`, `play()` |
| Notebook and map | `openBook()`, `drawMap()`, hints |
| Starting | Permissions, start buttons, debugging access |

## Views

A view is a number: `scene * 4 + time`.

| Time | Meaning | Roll |
|---|---|---|
| 0 | Now, or latest | 0° |
| 1 | That night | -90° |
| 2 | Before | 90° |
| 3 | Locked view | 180° |

`RING` lists the times clockwise from upright: `[0, 2, 3, 1]`. `W[view]` holds a view's name, colours and light.

## State

`state` is plain JSON and holds all progress:

- `views`: which views are open
- `been`: which views have been visited
- `notes`: clues seen, as `"view:id"`
- `read`: clue texts seen, used by the stars in guidance mode
- `flags`: story facts, such as `need`, `aspirin`, `boat`, `scarf`. Those that move the present, in order: `told`, `named`, `shown`, `sent`. `home` is the ending
- `scene`: the current scene
- `easy`: guidance on or off

When the page runs as a Claude artifact, `state` survives a page update through `window.claude.hot`. Elsewhere those calls do nothing and progress is lost on reload.

## Clues

```js
C(id, [x, y, z], radius, title, text, { act, opens, seen, when })
```

- `text`: a string, or a function that returns one.
- `act`: a function returning `{label, run}` for a button, or something falsy for none.
- `opens`: a view to unlock when the clue is seen.
- `seen`: an effect. It runs on every frame while the clue is shown, so it must be safe to repeat.
- `when`: the clue exists only while this returns true.

`link(label, view, message)` makes an `act` that unlocks a view and moves there. Only link views with the same time number, because the phone doesn't turn during a link.

`play()` picks the clue closest to the centre of the view, relative to its size. It ignores walls, so don't put a clue behind something solid.

## Each frame

`frame()` does this:

1. Reads input into camera axes, and the roll into `dialV`.
2. `turnHud()` turns the interface to the nearest quarter.
3. `tuned()` works out the two neighbouring views, the mix between them, the static, and whether a locked view is in front.
4. `draw()` renders. `bleedThrough()` may first mix in a newly opened view, in guidance mode only.
5. `play()` handles clues and scene changes.
6. `score()` schedules sound.

`moment(title, lines)` shows a full page over the scene. It is used each time the present moves by one breath.

An exception in any step repeats every frame and stops the steps after it.

## Motion

`motionCam()` turns the browser's `alpha`, `beta` and `gamma` into camera axes. The roll comes from the device's own axes, so automatic screen rotation doesn't disturb it. `turnHud()` subtracts the browser's screen angle for the same reason. When the phone points almost straight up or down, the last roll is kept, because roll means little there.

The sensor needs https and, on iOS, a permission request from a tap. If no reading arrives within a second, the game offers dragging instead.

## Geometry

Units are metres. The player is near the origin and faces -z, with +x to the right. Each builder runs once per view at start and bakes everything into one vertex list.

- `box`, `limb` (a tapered tube), `ball` and `quad` are the primitives.
- `letters` writes signs from a small built-in block font. Add a letter to `FONT` before using it.
- `kestrel` is the boat, used in two scenes.
- `fig` makes a person, `cloth` a strip of fabric. `chair` and `glass` are ready-made props.
- `shade` adds an invisible box that casts a shadow. At most 12 per view are used.

Materials are a number: 0 plain, 1 wall planks, 2 floor planks, 3 glowing, 4 red accent.

A view whose contents change has extra meshes. `EXTRA` lists them, each with the view it is based on (`of`) and what differs. The builder receives that entry as its second argument, and `meshFor()` picks one from the flags. `stage()` counts how far the hallway's present has moved.

## Rendering

One shader draws everything: one lamp per view, shadows by ray against the shadow boxes, then three-colour toning, hatching and bright edges.

Between two views, both are drawn. Each keeps its own share of small screen cells, which gives the dissolve. Pixel density is capped at 1.75 to keep phones fast.

`draw()` has a local `F`, the focal scale, which hides the story helper `F()`. Use `state.flags` there.

## Sound

All sound is synthesised. `MOOD` has one entry per view: the chord, tempo, how many notes survive, and which single sounds may occur. `TUNE` is the shared melody. `score()` places the next note, chord, wave, bird or leak when its time comes. Nothing loops continuously.

## Adding a scene

1. Add an entry to `SCENES`: name, eye position, four time names, four lights.
2. Write a builder for its geometry and add it to `BUILDERS`.
3. Add four entries each to `CLUES`, `LOCK` and `MOOD`.
4. Update `LINKS`, `HINTS` and the map comment. A link between scenes that aren't neighbours needs a third number: where its line runs past the edge of the map.
5. Update `STORY.md` and `GAME.md`.

The map, the notebook and the extra meshes adapt to the number of scenes.
