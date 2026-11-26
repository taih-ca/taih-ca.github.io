# taih-ca.github.io

Website for the **Transdisciplinary Artificial Intelligence Hub (TAIH)** at the
University of Calgary — *Bringing AI Researchers Together*.

Built with [Jekyll](https://jekyllrb.com/) and hosted on GitHub Pages at
**https://taih-ca.github.io**. The design follows the
[DENOS Lab](https://denoslab.com) academic-site style, themed with the TAIH
brand palette (crimson `#bb1620`, orange `#ee7706`, tan `#f1caa4`, black).

## Editing content

Most content is data-driven — edit the YAML files in `_data/`, no HTML needed:

| File | Controls |
|------|----------|
| `_data/research.yml` | Flagship research themes |
| `_data/events.yml`   | Recurring events / activities |
| `_data/team.yml`     | Directors |
| `_data/sponsors.yml` | Sponsors & partners |
| `_data/news.yml`     | Announcement banner (newest first) |
| `_config.yml`        | Site title, nav, contact info, external links |

### News posts

Each post is a Markdown file in `_news/` (e.g. `_news/our-vision.md`). Its
images go in a sub-folder of `assets/img/news/` named `YYYYMMDD-<post-name>`,
using the post's `date` and file name (e.g. `date: 2025-11-15` →
`assets/img/news/20251115-our-vision/`). To show a cover image on the home page
and news list, drop the image in that folder and add to the front matter:

```yaml
cover: cover.jpg                 # file name inside assets/img/news/YYYYMMDD-<post-name>/
cover_alt: "Panelists on stage"  # optional alt text
```

The cover also appears at the top of the article. To add a photo grid at the
end of the article, list the files (from the same folder):

```yaml
gallery:
  - file: IMG_3783.webp
    alt: "A speaker in front of the title slide"
```

Convert phone photos (HEIC/JPEG) to WebP at 1600px on the long edge before
adding them, e.g. `sips -s format jpeg -Z 1600 in.HEIC --out tmp.jpg && cwebp -q 80 tmp.jpg -o out.webp`.

Posts without a `cover` show `assets/img/news/placeholder.svg`. Images around
800×500 (8:5) fit the card best; other sizes are cropped to fill.

Page sections live in `index.html`; shared chrome in `_layouts/default.html`
and `_includes/`. Styles are in `assets/css/taih.css`. Brand logos are in
`assets/img/` (originals kept in `logos/`).

## Running locally

```bash
bundle install
./bin/serve
```

Then open <http://localhost:4000>. Pages live-reload as you edit.

`bin/serve` wraps `bundle exec jekyll serve` and preloads `bin/ruby4_compat.rb`,
a tiny shim needed on Ruby 3.2+ because the `github-pages` gem pins an old
Liquid that still calls the removed `String#tainted?`. The shim is local-only
and has no effect on the GitHub Pages build.

## Deploying

Push to the `main` branch — GitHub Pages builds and deploys automatically.
