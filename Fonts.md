# Fonts

cvmaker can use a font from four places. Pick whichever fits:

| You want | Set |
|---|---|
| The classic Helvetica/Arial look, offline | nothing (the default) |
| Any family from fonts.google.com | `font.family: Inter` |
| A font installed on your computer or shipped with your CV | `font.family: <name>` |
| Font files with unusual names | `font.files: …` |

## 1. Embedded: Liberation Sans

The default font, *Liberation Sans*, is built into the binary. It has the same metrics as Helvetica and Arial, covers every Latin-script language (Turkish, German, Polish, Vietnamese, …) and needs no network access.

```yaml
font:
  family: Liberation Sans
```

## 2. Google Fonts

Use any family name from [fonts.google.com](https://fonts.google.com), exactly as it is written there:

```yaml
font:
  family: Inter
  weight: 300        # optional, default 400
  bold_weight: 600   # optional, default 700
```

On the first build cvmaker downloads static TrueType files for regular, bold, italic and bold italic, then caches them. Later builds work offline.

Notes:

- Variable fonts are no problem: Google serves static instances for the weights you ask for.
- Missing styles fall back to the nearest available one. A family without italics uses its upright faces, and a single-weight family uses that weight for bold too.
- Different weights are cached separately, so you can switch between them freely.

Families that suit the Swiss style:

| Family | Character |
|---|---|
| Inter | Neutral and very legible; the modern default |
| Work Sans | Slightly wider and friendly |
| IBM Plex Sans | Technical, with a distinct personality |
| Public Sans | Neutral, close to Helvetica |
| Manrope | Geometric, modern |
| Archivo | Grotesque, compact |
| Roboto | Familiar, compact |

### Cache

| OS | Folder |
|---|---|
| Linux | `~/.cache/cvmaker/fonts` (or `$XDG_CACHE_HOME/cvmaker/fonts`) |
| macOS | `~/Library/Caches/cvmaker/fonts` |
| Windows | `%LocalAppData%\cvmaker\fonts` |

Delete the folder to force a fresh download.

## 3. Installed and project fonts

With any family other than Liberation Sans, cvmaker first looks for the files locally, in this order:

1. a `fonts/` folder next to your CV (handy for committing fonts with your CV),
2. your user font folder (`~/.local/share/fonts`, `~/.fonts`; macOS `~/Library/Fonts`; Windows `%LocalAppData%\Microsoft\Windows\Fonts`),
3. the system font folders (`/usr/local/share/fonts`, `/usr/share/fonts`; macOS `/Library/Fonts`, `/System/Library/Fonts`; Windows `%WINDIR%\Fonts`).

Files are matched by name, ignoring case, spaces, dashes and underscores. For the family `IBM Plex Sans`:

| Style | Accepted file names |
|---|---|
| regular | `IBMPlexSans-Regular.ttf`, `IBMPlexSans.ttf`, `…-Book.ttf`, `…-Roman.ttf` |
| bold | `IBMPlexSans-Bold.ttf` |
| italic | `IBMPlexSans-Italic.ttf`, `…-Oblique.ttf`, `…-RegularItalic.ttf` |
| bold italic | `IBMPlexSans-BoldItalic.ttf`, `…-BoldOblique.ttf` |

All four styles must be found. If a family is found but a style is missing, cvmaker stops and asks you to list the files explicitly.

### `font.source`

| Value | Behavior |
|---|---|
| `auto` (default) | Local first; if no file of the family exists locally, Google Fonts |
| `local` | Local only; never uses the network |
| `google` | Always Google Fonts, even if the family is installed (useful for `weight`, which only applies to Google downloads) |

## 4. Explicit files

```yaml
font:
  files:
    regular: fonts/Helvetica-Neue-Roman.ttf
    bold: fonts/Helvetica-Neue-Bold.ttf
    italic: fonts/Helvetica-Neue-Italic.ttf
    bold_italic: fonts/Helvetica-Neue-BoldItalic.ttf
```

All four are required; you may point several of them at the same file. Paths are relative to the file that sets them. `font.files` wins over `font.family`.

## Supported formats

Only **TrueType** fonts (`.ttf` with glyf outlines) can be embedded.

| Format | Supported |
|---|---|
| `.ttf` (TrueType) | yes |
| `.otf` (OpenType CFF) | no; use the `.ttf` version or Google Fonts |
| Variable `.ttf` | not recommended; use static files or Google Fonts, which serves static instances |
| `.t1`, `.pfb` (Type 1) | no |
| `.woff`, `.woff2` | no |

Only the glyphs you use are embedded, so even large fonts keep the PDF small.

## Licenses

Fonts you embed in a PDF must allow embedding. Liberation Sans and all Google Fonts families (SIL OFL or Apache 2.0) do. For commercial fonts such as Helvetica Neue, check your license.
