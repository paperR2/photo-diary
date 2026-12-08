# photo-diary

## How the site is built

GitHub Pages builds this site with [Jekyll](https://jekyllrb.com) on every push to `main`.

- `_entries/001.md` … `_entries/031.md`: one file per diary day. The front matter holds
  `day`, `title` and `image`; the text below it is the entry (a blank line starts a new paragraph).
  Each becomes `html/001.html` … `html/031.html`.
- `_layouts/entry.html`: the template every entry page uses (header, photo, text, previous/next).
- `html/entries.html`: the thumbnail grid, generated from the entry files.

## Preview locally

One-time setup (needs Homebrew):

    brew install ruby@3.3
    bundle config set --local path vendor/bundle
    PATH=/opt/homebrew/opt/ruby@3.3/bin:$PATH bundle install

Then, each time:

    PATH=/opt/homebrew/opt/ruby@3.3/bin:$PATH bundle exec jekyll serve

and open http://localhost:4000. The page rebuilds when you save a file.
