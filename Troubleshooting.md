# Troubleshooting

Errors are printed as `cvmaker: <message>`. Find yours below.

## Command line

**`no cv.md in this folder; pass a Markdown file or run "init" to create one`**
You ran `cvmaker` without a file name in a folder without `cv.md`. Pass the file (`cvmaker resume.md`) or `cd` into your CV folder.

**`expected one Markdown file`**
More than one file name was given. Build files one at a time: `cvmaker a.md && cvmaker b.md`.

**`unknown command "…" (see cvmaker help)`**
The first argument is neither a command nor a `.md` file. Check the spelling, or that your CV file ends in `.md`.

**`… already exists`** (from `init`)
`init` never overwrites files. Choose another folder or delete the files first.

## Configuration

**`yaml: unmarshal errors: line N: field X not found in type config.Config`**
An unknown key, usually a typo or a key at the wrong level. For example, `font_size` should be `size` under `font:`. The message says whether the problem is in the config file or the front matter. See [Configuration](Configuration) for every key.

**`page: unknown size "A5" (use A4, Letter or Legal)`**
Only these three sizes are supported.

**`colors.text: invalid color "red"`**
Use hex values in quotes: `text: "#ff0000"`. Without quotes, YAML treats `#…` as a comment.

**`font.size: must be greater than 0`** (or `line_height`, `name_size`, …)
The value is zero, negative or missing a number.

**`font.files: set all of regular, bold, italic and bold_italic`**
Explicit font files need all four styles. Point several at the same file if the font has fewer styles.

**`font.source: "…" is not one of auto, local, google`**, **`photo.shape: …`**, **`photo.position: …`**
Use one of the listed values.

**`font.weight: 450 is not one of 100, 200, ... 900`**
Weights are multiples of 100.

## Fonts

**`font: "X" was not found on Google Fonts (HTTP 400); check the spelling at https://fonts.google.com`**
The family name must match Google Fonts exactly, including spaces: `IBM Plex Sans`, not `IBMPlexSans`. If you meant a local font, it wasn't found locally either; see below.

**`font: no TrueType (.ttf) files found for family "X"; …`** (with `source: local`)
cvmaker looks for `X-Regular.ttf` and so on in `./fonts` and the system font folders. Check that:
- the files are `.ttf` (`.otf` doesn't work),
- the names follow the `Family-Style.ttf` scheme (see [Fonts](Fonts#3-installed-and-project-fonts)),
- or list the files under `font.files`.

**`font: family "X" has no bold italic style; list the files under font.files instead`**
Some styles were found locally, but not all four. List them explicitly, pointing missing styles at an existing file.

**`font: Google Fonts: … dial tcp …`** / **timeout**
No network. Build once while online, after which the font is cached, or use `source: local` with downloaded files.

**Characters appear as empty boxes**
The chosen font doesn't contain those characters. Liberation Sans and most Google Fonts families cover all Latin-script languages; for other scripts, pick a family that covers them (e.g. *Noto Sans*).

## Photo

**`photo: open /…/photo.jpg: no such file or directory`**
The path is relative to the file that sets it. In front matter, that's the CV's folder; in `config.yml`, it's the config's folder.

**`photo: … use a JPEG or PNG image (image: unknown format)`**
Convert the image (HEIC, WebP, …) to JPEG. See [Photo](Photo#image-formats).

## Layout

**A section title or entry title is alone at the bottom of a page**
This shouldn't happen; cvmaker moves titles to the next page with their first lines. If you see it, please open an issue with the Markdown.

**Lines have big gaps between words**
That's justification on a line with few, long words. Rephrase, or set `justify: false`.

**Two lines that should be separate are joined**
Check `hard_wraps`. With `false`, single newlines are joined; use a blank line or a trailing `\`.

**The PDF is larger than expected**
The usual cause is a large photo; a 600×600 px JPEG is plenty. Fonts are subset to the glyphs you use: the sample CV with all four styles is about 55 KB.

## Still stuck?

Open an issue at [github.com/obk/cv-maker/issues](https://github.com/obk/cv-maker/issues) with the command, the full error and, if possible, a minimal `cv.md` that reproduces it.
