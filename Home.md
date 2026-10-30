# cvmaker

**cvmaker** turns a CV written in Markdown into a clean, Swiss-minimal PDF. It is a single Go binary: no LaTeX, no browser, no external tools.

```sh
cvmaker init my-cv && cd my-cv && cvmaker    # cv.md + config.yml -> cv.pdf
```

![preview](https://raw.githubusercontent.com/obk/cv-maker/main/docs/preview.png)

## Guide

| Page | What's in it |
|---|---|
| [Installation](Installation) | `go install`, prebuilt binaries, PATH setup |
| [Quick Start](Quick-Start) | From zero to a PDF in two minutes |
| [Writing Your CV](Writing-Your-CV) | How each Markdown element becomes part of the page |
| [Configuration](Configuration) | `config.yml`, front matter and every setting |
| [Fonts](Fonts) | The embedded font, Google Fonts, installed fonts and font files |
| [Photo](Photo) | Adding a header photo |
| [Command Line](Command-Line) | `build`, `watch`, `init`, flags |
| [Recipes](Recipes) | Several languages, fitting on one page, CI builds and more |
| [Troubleshooting](Troubleshooting) | Every error message and how to fix it |

## How it works

```
cv.md ──► front matter split ──► Markdown parser ──► CV model ──► layout ──► cv.pdf
config.yml ──► settings ─────────────────────────────────────────────┘
```

1. **Settings** are layered. The built-in defaults come first, then `config.yml`, then the front matter at the top of `cv.md`.
2. **Markdown** is parsed (CommonMark, plus definition lists, autolinks and smart punctuation) into a small model: the name, header lines, sections, entries, paragraphs, lists and two-column rows.
3. **Layout** is done by cvmaker's own small typesetter. It breaks and justifies lines, keeps headings with their content across page breaks and embeds only the glyphs you use. A typical CV comes out at about 50 KB.

The source code and issue tracker are at [github.com/obk/cv-maker](https://github.com/obk/cv-maker).
