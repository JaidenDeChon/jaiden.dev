# Notes for agents

## Package management

Use Bun for everything. No npm, yarn, or pnpm.

## Project share images

Projects that publish their own share image are linked, not copied: `image` in
`lib/constants/projects/projects-list.ts` holds the live URL on that project's
own site, so restyling a share card there updates the card and the `og:image`
here with nothing to re-sync. jaiden.dev itself is the exception and stays
local.

- A *rename* on the far side still breaks the link, and a *restyle* leaves the
  resume's copies showing old art. `bun run check:share-images` catches both and
  runs during the Netlify build, so either fails the deploy. It only fails on a
  definite answer — a 404, a 200 that hands back HTML, or a source whose hash has
  moved — and shrugs off hosts it cannot reach.
- Remote hosts must be listed twice, in `image.domains` (`nuxt.config.ts`) and
  `remote_images` (`netlify.toml`). On Netlify, @nuxt/image routes every image
  through the Netlify Image CDN, which refuses hosts it wasn't told about.
- The resume can't link anything, since it prints to a PDF, so it keeps its own
  copies under `public/img/resume/`. `lib/data/resume-thumbnail-sources.json`
  records the art each was cut from and that art's hash; drift against those
  hashes is what the check notices.

### After a project restyles its share card

    bun run resume:thumbnails   # re-cut thumbnails whose art changed, re-record the hashes
    bun run resume:pdf          # the PDF carries the thumbnails, so reprint it

Commit the thumbnails, the manifest and the PDF together. Cut the thumbnails
with the project's own sharp — `bun run resume:thumbnails`, never an ad-hoc
script run from outside the repo, which picks up a different libvips and
rewrites thumbnails with no visible change.

## The resume

`/resume` is a real page, not a PDF viewer. `public/jaiden_dechon_resume.pdf` is
a build artifact printed from that page, kept at that path because external
links point at it.

- Content lives in `lib/data/resume.ts`. Editing the resume should be a change
  to that file and nothing else — the components under `components/resume/` are
  purely presentational.
- `bun run resume:pdf` regenerates the PDF. It boots its own dev server, so
  nothing needs to be running first.
- Pages are paginated by hand. The slice constants at the top of
  `pages/resume.vue` decide which entries land on which sheet. Sheets are fixed
  height and clip silently, so if content grows, adjust those slices — the
  generator measures every column and exits non-zero with the exact overflow
  rather than shipping a clipped page.
- Never hand-edit the PDF. A previous change patched it with `pypdf`; that work
  is lost the next time the page is printed.

### The PDF is not reproducible byte-for-byte

Regenerating produces a different file every run even when nothing has changed —
same byte count, identical text, identical images, but a different trailer ID
from Skia (Chromium's PDF writer). `bun run resume:pdf` will therefore always
leave `public/jaiden_dechon_resume.pdf` showing as modified in `git status`.

Confirm the content actually changed before committing it, otherwise the diff
carries a meaningless binary churn. Comparing extracted text is enough:

```bash
git show HEAD:public/jaiden_dechon_resume.pdf > /tmp/committed.pdf
pdftotext /tmp/committed.pdf - > /tmp/committed.txt
pdftotext public/jaiden_dechon_resume.pdf - > /tmp/current.txt
diff /tmp/committed.txt /tmp/current.txt
```

If that reports no difference, restore the committed copy with
`git checkout public/jaiden_dechon_resume.pdf` and leave it out of the commit.

## Humanizing the site's copy

`.claude/agents/copy-humanizer.md` rewrites the words in one file at a time
with the vendored humanizer skill (`.claude/skills/humanizer/`), keeping every
fact, and the `humanize-copy` skill runs it on a loop. The queue, the ledger
(`.claude/humanized-copy.json`) and the check that proves only copy changed
live in `scripts/humanize_copy.py`. A resume change still goes through
`bun run resume:pdf` and the PDF text comparison above.
