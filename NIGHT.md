# The night test

**Spoilers.** This branch, `night-timeline`, tests a different core for the game. It isn't meant to be merged as it is. `main` holds the full story.

`GAME.md`, `STORY.md` and `ARCHITECTURE.md` still describe `main`. Where they differ from this file, this file is right for this branch.

## Why

Playtesting the full story showed two problems:

- Players couldn't keep track of how the scenes and views relate in time.
- Looking at the right object opened the next view, so sweeping everything was the best strategy and nothing had to be understood.

## What changes

1. **Looking never unlocks anything.** The present, this morning and all eight moments of that night are open from the start.
2. **Texts describe and never conclude.** They must not state an order or an answer.
3. **The player builds the timeline** in the notebook. Moments of the night carry a place and a picture, never a time.
4. **The player answers the detective** with two memories that disprove his report. This happens only in the hallway now.
5. **Wrong answers don't say what is wrong.** The timeline is judged only as a whole.
6. **Directions:** upright is this morning, left and upside down are that night. The day before, to the right, is closed in this test.

## Solution

The order, and what settles each step, is in the comment above `NIGHT` in `index.html`.

The report is disproved by one memory from `ELSEWHERE` and one from `ALIVE`, once the timeline holds. The trap is Ilona's hand in the cabin window: she was alive then, but five minutes too early to matter.

## What to find out

- Is putting the night in order fun, or just a chore?
- Which neighbouring moments do players swap, and why?
- Do they notice the ring and the scarf without help?
- Can they find two memories that work together?

## If it works

Rebuild the rest of the story on it: one shared day before, claims after each scene, and older memories moved or cut.

## Limits

Progress isn't saved. Reloading starts again.
