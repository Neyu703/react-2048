# react-2048

> **This repository has moved to [Neyu703/2048](https://github.com/Neyu703/2048/tree/develop/react),** together with
> the other two versions and the whole history. Play at https://neyu703.github.io/2048/react/.
> The issues stay here to read.

2048 in React and TypeScript, with Redux and SCSS. It plays exactly like
[rust-2048](https://github.com/Neyu703/rust-2048) and
[blood-2048](https://github.com/Neyu703/blood-2048), so the three can race each other.

|                                            | Touch         | Key                |
| ------------------------------------------ | ------------- | ------------------ |
| Move                                       | Swipe         | Arrow keys or WASD |
| New game                                   | New           | `R`                |
| Undo the last move, new game or solver run | Undo          | `U`                |
| Let the solver play                        | Auto          | `P`                |
| Board size and seed                        | 4 × 4         | `B`                |
| Performance figures                        | Tap the title | `F`                |

**Sizes** go from 3 × 3 to 1000 × 1000. Large boards get one new tile per 16 cells and move, so they
fill up like the classic one. Best scores count per size.
From about 20 × 20 on a phone the tiles are plain colours, and a million cells become one image.

**Seeds:** the same seed, size and moves always give the same game. Every end screen names the seed.

**Solver:** on 4 × 4 an expectimax search, which usually reaches 8192; other sizes search less deeply.
It makes one move per frame. Its games do not count towards the best score, and Undo returns to
where it took over.

The board and your best scores stay in your browser.

The **performance figures** are the frame rate now and on average, the 1 % low, the
worst frame, the time React needs to update the page for one frame, and how many moves per second the rules manage
on this device, or the time per move once the solver plays. The display caps the frame rate, so the
last two say more about speed. While the
figures are shown the game draws continuously, which costs battery.

The dialog for size and seed names the running build. Add `?log` to the address to get a button that
shares a short diagnostics report (or copies it).

On an iPhone, open the link in Safari and choose "Add to Home Screen". The game then starts
full screen and works offline. New versions load by themselves while the app is in the background
or before the first move.

## What is where

| Path              | Content                                                           |
| ----------------- | ----------------------------------------------------------------- |
| `src/engine/`     | Rules, chance, solver, saves and frame rate, all without React    |
| `src/store/`      | The state in Redux, loading and saving                            |
| `src/components/` | The interface: elements up to 20 × 20, a canvas for larger boards |
| `src/controls.ts` | Keyboard, swipes and the loop that runs once per frame            |
| `sw.template.js`  | The offline cache; the build fills in its files                   |

## Build and test

```sh
pnpm install
pnpm check && pnpm test
pnpm dev
```

`pnpm solve 4 42 2000` lets the solver play 2000 moves on a 4 × 4 board from seed 42 and prints a
fingerprint. Every implementation of this game has to print the same one, which makes their times
comparable.

A push to `develop` deploys to GitHub Pages (Pages > Source must be "GitHub Actions").

## Credits

2048 was created by [Gabriele Cirulli](https://github.com/gabrielecirulli/2048). The weights of the
solver come from [Robert Xiao's 2048 AI](https://github.com/nneonneo/2048-ai) (MIT).
