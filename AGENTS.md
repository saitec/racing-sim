# For agents

A folio you drive through, built on Bruno Simon's folio-2025. three.js, Rapier and Vite.

```bash
cp .env.example .env        # without this the intro never ends
npm install --force
npm run dev
npm run build
```

## Where things are

- `sources/data/*.js`: **the words.** Career, projects, lab, social, booking.
- `sources/`: the game. `static/`: models, textures and sounds, compressed.
- `npm run cards`: paints the career labels and the what, how and why cards. Needs Chrome.
- `scripts/saitec-letters.mjs`: rebuilds the 3D letters and the road.

## Going live

**Pushing to `main` doesn't publish.** `npm run deploy` does: it builds, then replaces the whole `gh-pages` branch. It works from the files on your disk, so deploy only from a clean, merged `main`. Ask Sai before you run it.

`npm run build:time` makes the booking site from the same code. That goes to [saitec/time](https://github.com/saitec/time), so a change here may need both.

## Rules

1. Edited `sources/data/`? Run `npm run cards` too, or the painted cards keep the old words.
2. The career road is Sai's real life. Don't add or round anything.
3. Bruno Simon's notice stays in `license.md`, in the build and in the game.
4. Test with `#debug`. Check a slow computer too: it drops its own resolution.
5. Never make a test booking. The slots are Sai's real calendar.

## Done means

It builds, you drove to the thing you changed, the console was clean, and `#time` still opens the booking.
