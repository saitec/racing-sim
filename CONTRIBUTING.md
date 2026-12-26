# Changing something

## Common jobs

| I want to | Go to |
|---|---|
| Change a job, a project or a link | `sources/data/`, then `npm run cards` |
| Change the calendar, city or topics | `sources/data/time.js` |
| Change the hummingbird | `sources/data/hummingbird.js` |
| Fix the README | The pencil on GitHub |

## Run it

```bash
cp .env.example .env
```

```bash
npm install --force
```

```bash
npm run dev
```

Drive to what you changed. Then try it on a phone.

## Going live

Merging to `main` changes nothing online. From a clean, up-to-date `main`:

```bash
npm run deploy
```

It replaces the live site with whatever is in your folder, so ask Sai first. If the booking changed, [saitec/time](https://github.com/saitec/time) needs a new build as well.

**To undo:** revert the commit on `main`, then deploy again.

## You see this, do that

| You see | Do |
|---|---|
| The intro never ends | You skipped `.env` |
| The card shows the old words | `npm run cards` |
| `npm run cards` can't find Chrome | Set `CHROME=/path/to/chrome` |
| Merged, and the site is the same | Nobody deployed |
