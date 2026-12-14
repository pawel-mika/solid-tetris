# Solid Tetris

This is a simple Tetris game written in TS/[Solidjs](https://solidjs.com).

Just to practise and fun.

This is still work in progress, until I will have the time, ideas and strength to add new features:)

## Development

Requires Node.js 22+ and `pnpm`.

```bash
pnpm install              # install dependencies
pnpm run dev              # dev server at http://localhost:5000/solid-tetris/
pnpm exec tsc --noEmit    # type-check
pnpm run build            # production build to dist/
pnpm run serve            # preview production build
```

Deploy to GitHub Pages runs from `master` (or manually via `./deploy.sh`).

## Playing the game

Pretty standard tetris by default:

* Arrows left/down/right to move,
* Arrow up to rotate
* p to pause

But you can rearrange according to your preferences.

### Autopause

Whenever the game window loses focus, the game is automatically paused.

### Game save

If you close the window or reload the page during in-game, the save would be created.
When you later get back to the game and the save would be discovered, you'll see modal
window with question whether you want to load it.

Save will be only created if
another is not present already or if the game is in progress (not in game over state).

### Game modes

Now we have something completely new - game modes!

* Classic - you play as you did since begining - every 5000pts, game speeds up;
* Endless - you can play without any speed ups, with the constant drop speed, (almost) endless;
* Arcade - while playing in endless mode, there will be some perks drawn on each full lines you've cleared.

## Example video of a new arcade mode

https://github.com/pawel-mika/solid-tetris/assets/1396931/cc8d4b76-715c-40e1-bd5c-e81198da1247

## Example WIP Screen

![Screen](./docs/assets/game_screen_1.png)

## Working game

You can see the game in action deployed on [github pages](https://pawel-mika.github.io/solid-tetris/). Enjoy!
