# Mohit Saharan: academic website

Source for [mohit-saharan.com](https://mohit-saharan.com), the personal research website of Mohit Saharan, a doctoral student in Accounting at the Indian School of Business. It is a [Jekyll](https://jekyllrb.com) site served by GitHub Pages.

## Structure

| Path | Content |
|---|---|
| `_pages/about.md` | Home page |
| `_pages/research.md` | Research interests, works in progress, presentations, professional activities |
| `_pages/teaching.md` | Teaching |
| `_pages/cv.md` | CV page (embeds the PDF) |
| `_pages/contact.md` | Contact details and profile links |
| `files/Mohit_Saharan_CV.pdf` | The CV shown on the site (the only CV file published) |
| `_data/navigation.yml` | Header menu |
| `_config.yml` | Site title, author profile and sidebar links, build settings |
| `_sass/_academic.scss` | Site styling (serif, ruled bold headings, reference-style lists) |
| `CNAME` | Custom domain |

## Hidden content

Pages and posts with `published: false` in their front matter are not built. The blog (`_posts/`) and the post archive pages are hidden until posts are added. To publish one, delete that line.

## Running locally

```bash
bundle install
bundle exec jekyll serve
```

The site is then served at `http://127.0.0.1:4000`.

## Credits

Built on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template, which is forked from the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) Jekyll theme by Michael Rose. Both are MIT licensed; see `LICENSE`.
