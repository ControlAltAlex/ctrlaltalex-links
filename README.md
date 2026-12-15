# ctrlaltalex-links

Everything on [ctrlaltalex.com/links](https://www.ctrlaltalex.com/links/): deals,
kit, videos, brands and socials.

**Edit it at [ctrlaltalex.com/links/admin](https://www.ctrlaltalex.com/links/admin/)**, not here.
The editor saves `links.json` straight to this repo, and pictures and clips you
upload go into `media/`. Changes go live without a site deploy. The page reads
this file from GitHub, which caches it for up to 5 minutes.

Every save is a commit, so the history is a full undo list. To roll back, open an
older version of `links.json` and copy it back.

The site keeps a bundled copy in `links/data.js` in case GitHub can't be reached.
Before a site deploy, run `node scripts/pull-links.mjs` in the site repo to bring
that copy up to date.
