# OSFinder device catalog

The device catalog for the OSFinder app: which Apple devices can run which OS versions, plus
recent betas and release candidates. It is rebuilt every day and published as the
[`catalog` release](../../releases/tag/catalog):

- `OSFinder.sqlite` — the catalog (about 0.5 MB, SQLite)
- `catalog.json` — when it was built, its size and SHA-256; the app reads this first and
  downloads the catalog only when it is newer than its own

`catalog.json` in this repository is a copy of the latest manifest.

Data from [AppleDB](https://appledb.dev), [endoflife.date](https://endoflife.date) and Apple's
developer release feed. Not affiliated with Apple.
