# annabellachow.com

Personal website for Annabella Chow, built with [Jekyll](https://jekyllrb.com/).
Pages: Home, Research, Taekwondo, Music, Farm, Writing (blog).

## Requirements

- Ruby 2.7.7 (managed with [rbenv](https://github.com/rbenv/rbenv); `.ruby-version` selects it automatically in this folder)
- Bundler (comes with the Ruby install)

One-time setup — install the dependencies (Jekyll etc.) into `vendor/bundle`:

```sh
bundle install
```

If a gem fails to build a native extension, make sure the Xcode license is accepted:
`sudo xcodebuild -license accept`, then rerun `bundle install`.

## Run locally

```sh
bundle exec jekyll serve --livereload
```

Then open <http://localhost:4000>. Pages rebuild automatically when you save a file,
and the browser refreshes itself (via `--livereload`).

**Exception:** changes to `_config.yml` are only picked up on a restart — stop the
server (Ctrl-C) and run the command again.

To just build the site without serving it (output goes to `_site/`):

```sh
bundle exec jekyll build
```

## Editing content

| What | Where |
|------|-------|
| Site title, tagline, social links, nav tabs | `_config.yml` |
| Page text | `index.md`, `research.md`, `taekwondo.md`, `music.md`, `farm.md` |
| Blog posts | `_posts/YYYY-MM-DD-title.md` — copy `_posts/2000-01-01-template.md` (it shows all the Markdown you can use; delete its `published: false` line in your copy) |
| Photo galleries (Taekwondo/Farm) | the `gallery:` list at the top of the page file; drop image files in `assets/images/` |
| Header photo | `assets/images/avatar.jpg` (a ~600px square; keep full-res originals in `images/`, which is excluded from the built site) |
| Styling (colors, fonts, layout, dark mode palette) | `assets/css/main.css` |
| Page shell (header, nav, icons, theme toggle) | `_layouts/default.html` |
| Gallery/album/lightbox component | `_includes/photo-gallery.html` |

Tips:

- Placeholder text is marked `[PLACEHOLDER: ...]` — search the repo for `PLACEHOLDER`
  to find anything not yet filled in.
- YouTube embed instructions are in a comment in `taekwondo.md`; SoundCloud in `music.md`.
- Resize photos before adding them (phone photos are often 3–10 MB). Quick macOS one-liner:
  `sips -Z 1600 -s formatOptions 80 photo.jpg --out assets/images/photo.jpg`

## Deploying (later)

The plan: push this repo to GitHub, enable GitHub Pages (build with GitHub Actions so
it uses this Jekyll version), add a `CNAME` file containing `annabellachow.com`, and
point Porkbun DNS at GitHub Pages (A records for the apex + a `www` CNAME).
Don't commit `_site/`, `vendor/`, or `.jekyll-cache/`.
