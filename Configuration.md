# Configuration

## Where settings come from

Settings are applied in three layers. Each layer overrides only the keys it sets:

1. **Built-in defaults.** These reproduce the swiss-minimal-cv look.
2. **`config.yml`** (or `config.yaml`) in the same folder as the CV, or the file given with `-c`.
3. **Front matter** at the top of the CV file.

Front matter is handy for per-file differences:

```markdown
---
lang: tr
title: Alex J. Random – Özgeçmiş
---
# Alex J. Random
```

Notes:

- Nested keys merge. `font: {size: 10}` in the front matter changes only the size and keeps the family from `config.yml`.
- **Unknown keys are errors.** A typo like `font_size:` is reported instead of being silently ignored.
- **Relative paths** (font files, photo) resolve against the folder of the file that sets them: `config.yml`'s folder for `config.yml`, and the CV's folder for front matter.
- If one layer sets `font.files`, it replaces a `font.family` from an earlier layer, and vice versa.

## Reference

Lengths are in **points** (1 pt = 1/72 inch ≈ 0.35 mm) unless marked *mm*.

### Document

| Key | Default | Description |
|---|---|---|
| `title` | name from `# Name` | PDF title metadata |
| `author` | name from `# Name` | PDF author metadata |
| `subject` | – | PDF subject metadata |
| `keywords` | `[]` | PDF keywords, e.g. `[go, devops]` |
| `lang` | – | Document language (`en`, `de`, `tr`, …). `tr` and `az` also turn on Turkish uppercasing (i → İ, ı → I). |
| `page` | `A4` | `A4`, `Letter` or `Legal` |

### Margins (*mm*)

| Key | Default |
|---|---|
| `margins.top` | `12.5` |
| `margins.bottom` | `12.5` |
| `margins.left` | `15` |
| `margins.right` | `15` |

### Font

| Key | Default | Description |
|---|---|---|
| `font.family` | `Liberation Sans` | Font family, see [Fonts](Fonts) |
| `font.source` | `auto` | `auto`, `local` or `google` |
| `font.weight` | `400` | Regular weight for Google Fonts (100–900) |
| `font.bold_weight` | `700` | Bold weight for Google Fonts (100–900) |
| `font.files.regular` / `.bold` / `.italic` / `.bold_italic` | – | Explicit `.ttf` files; all four are required |
| `font.size` | `10.5` | Body text size |
| `font.line_height` | `1.35` | Line height as a multiple of the size |
| `font.name_size` | `24` | Size of the name |
| `font.section_size` | `12` | Size of section titles |
| `font.meta_size` | `8.5` | Size of entry dates |

### Colors

Hex values, `#rrggbb` or `#rgb`. Quote them in YAML, since `#` starts a comment.

| Key | Default | Used for |
|---|---|---|
| `colors.text` | `"#000000"` | Body text, name, section titles |
| `colors.muted` | `"#333333"` | Header lines, entry dates, `***` dividers |
| `colors.rule` | `"#000000"` | The line under section titles |
| `colors.link` | `"#000000"` | Links in body text (header links stay muted) |

### Photo

| Key | Default | Description |
|---|---|---|
| `photo.path` | – | JPEG or PNG; empty means no photo |
| `photo.size` | `28` | Width and height in *mm* |
| `photo.shape` | `square` | `square`, `rounded` or `circle` |
| `photo.position` | `right` | `right` or `left` |

See [Photo](Photo).

### Spacing

Vertical space placed **before** each kind of block. It is skipped at the top of a page.

| Key | Default | Space before… |
|---|---|---|
| `spacing.header` | `4` | the header lines (below the name) |
| `spacing.section` | `11` | each `##` section |
| `spacing.entry` | `7` | each `###` entry except the first in a section |
| `spacing.block` | `2` | paragraphs and lists (not directly after an entry title) |
| `spacing.item` | `1.5` | each list item or two-column row after the first |

### Behavior

| Key | Default | Description |
|---|---|---|
| `hard_wraps` | `true` | Every source line is a line in the PDF. `false` gives standard Markdown, where lines are joined. |
| `justify` | `true` | Justify body paragraphs and list items |
| `uppercase` | `true` | Print the name and section titles in capitals |
| `underline_links` | `false` | Underline links |
| `rule_width` | `0.5` | Thickness of the section rule |

## Example: a lighter, airier look

```yaml
font:
  family: Inter
  weight: 300
  bold_weight: 600
  size: 10
  line_height: 1.45
colors:
  muted: "#666666"
  rule: "#cccccc"
spacing:
  section: 14
  entry: 9
justify: false
```

## Example: US Letter

```yaml
page: Letter
margins: {top: 12.7, bottom: 12.7, left: 15.9, right: 15.9}   # 0.5in / 0.625in
```
