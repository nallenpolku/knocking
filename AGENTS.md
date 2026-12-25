# Instructions for coding agents

Three knocks is a memory mystery for phones. The whole game is one file, `index.html`, with no build step and no libraries.

## Read first

| File | Read it before you |
|---|---|
| [DESIGN.md](DESIGN.md) | change anything the player sees, hears or does |
| [GAME.md](GAME.md) | change a mechanic |
| [STORY.md](STORY.md) | write or change a clue, a scene or a hint |
| [ARCHITECTURE.md](ARCHITECTURE.md) | change code |

`DESIGN.md` has a list of rejected ideas. Don't bring them back without asking.
`STORY.md` separates what is decided from what is only proposed. Don't build a proposal as if it were decided.

**On the branch `night-timeline`, read [NIGHT.md](NIGHT.md) first.** It tests a different core and overrides the other documents.

## Rules

- Add no dependencies and install no tools without asking first. If a dependency is approved, audit it for known issues before adding it.
- Keep the game in one readable file. Don't minify or bundle it.
- Comment code where the reason isn't obvious.
- When behaviour, story or structure changes, update the matching document in the same commit.
- Keep spoilers out of `README.md`, the page title, the page's meta description and commit messages.
- When you add or change a clue, check the whole path still works, and update `HINTS` and the map comment in the code.

## Checking a change

There is no automated test suite in the repository.

Syntax check:

```sh
sed -n '/<script>/,/<\/script>/p' index.html | sed '1d;$d' > /tmp/game.mjs && node --check /tmp/game.mjs
```

Run it locally with `python3 -m http.server`, open `http://localhost:8000` and choose "Look by dragging".

Then play the path in `STORY.md` from start to finish. In the browser console:

- `game.look(yaw, pitch)` aims the view, in degrees. Drag mode only.
- `game.tune(degrees)` sets the roll: 0 upright, 90 right, -90 left, 180 upside down. Drag mode only.
- `game.state` holds the progress.

Errors inside the frame loop repeat on every frame and can appear only in one view, so visit every view you touched.
Motion needs a real phone over https. Say so if you haven't tested on one.

## Publishing

GitHub Pages is meant to serve `main` directly, so a push to `main` goes to playtesters. Check before you push.
