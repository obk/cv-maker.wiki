# Recipes

## Several languages or variants

Keep the variants side by side and share one config:

```
my-cv/
├── config.yml        # shared layout
├── cv.en.md
├── cv.tr.md          # front matter: lang: tr
└── photo.jpg
```

```sh
cvmaker cv.en.md && cvmaker cv.tr.md
```

Put per-variant settings in the front matter:

```markdown
---
lang: tr
title: Alex J. Random – Özgeçmiş
photo:
  path: photo.jpg
---
# Alex J. Random
```

## Turkish CVs

Set `lang: tr`. Without it, uppercasing follows English rules and `istanbul` becomes `ISTANBUL` instead of `İSTANBUL`. The embedded font covers ç ğ ı İ ö ş ü, as do practically all Google Fonts families.

Common section names: *Profil, Deneyim / İş Deneyimi, Eğitim, Projeler, Yetenekler, Diller, Sertifikalar, Referanslar*.

## Fitting on one page

Try these in order, rebuilding each time with `cvmaker watch` running. Each step buys a few lines:

```yaml
spacing:
  section: 8
  entry: 5
font:
  line_height: 1.25
  size: 10
margins: {top: 10, bottom: 10, left: 13, right: 13}
```

Below 9.5 pt body text, readability suffers. At that point, cutting content is the better fix.

To check the page count:

```sh
pdfinfo cv.pdf | grep Pages
```

## Controlling page breaks

Section and entry titles are never stranded at the bottom of a page. If an automatic break still falls in an awkward place, force one:

```markdown
<!-- pagebreak -->

## Projects
```

## Checking what an ATS sees

Applicant tracking systems read the PDF's text layer. To see it yourself:

```sh
pdftotext -layout cv.pdf -
```

The text should appear in reading order, with real characters (not boxes) and no merged words. cvmaker's output is a single column with real text, so this normally just works. Keep it that way: don't put essential content in the photo, and keep contact details as plain text.

## Building in CI (GitHub Actions)

Get a fresh PDF on every push, with nothing to install:

```yaml
# .github/workflows/cv.yml
name: CV
on:
  push:
    branches: [main]
jobs:
  pdf:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: stable
      - run: go run github.com/obk/cv-maker/cmd/cvmaker@v0.1.0
      - uses: actions/upload-artifact@v4
        with:
          name: cv
          path: cv.pdf
```

If you use Google Fonts, the font is downloaded on each run. To build offline and reproducibly, commit the `.ttf` files in a `fonts/` folder instead.

## Keeping the CV in git

```
# .gitignore
cv.pdf
```

Ignore the PDF and build it when needed, or commit it if you want a download link in the repository. Markdown diffs make it easy to see what changed between applications. A tag per application (`git tag applied/acme-2026-10`) records exactly what you sent.

## Editor setup

- **VS Code:** open `cv.md` and `cv.pdf` side by side (with a PDF extension) and run `cvmaker watch` in the terminal.
- **Vim/Neovim:** `:!cvmaker` or an autocmd: `autocmd BufWritePost cv*.md silent !cvmaker %`.
- **Zed / Sublime:** add `cvmaker` as a build command.
