# Writing Your CV

A CV is an ordinary Markdown file. cvmaker gives a few elements a CV-specific meaning, and everything else is standard Markdown.

## Overview

| You write | You get |
|---|---|
| `# Name` | The name at the top: large, bold and uppercase |
| Lines under `# Name` | Header lines in the muted color |
| `## Section` | A section title with a rule underneath |
| `### Title \| Date` | An entry: bold title on the left, small date flush right |
| `#### Heading` | A small bold heading inside a section |
| Paragraphs | Body text, justified |
| `- item` / `1. item` | Bullet and numbered lists, which can be nested |
| `Term` + `: description` | Two-column rows (skills, languages, …) |
| `**bold**` / `*italic*` | Bold / italic |
| `[text](url)`, `<url>`, `<mail@x.com>` | Clickable links |
| `***` | A thin divider |
| `<!-- pagebreak -->` | A new page |

## Header

```markdown
# Alex J. Random

Full Stack Engineer · System Architect
+1 555 123 4567 · <alex@example.com> · [alex-dev.io](https://alex-dev.io)
[/in/random](https://linkedin.com/in/random) · [github.com/random](https://github.com/random)
```

- The first `# Heading` is the name. It is printed in capitals (unless `uppercase: false`) and used as the PDF title and author.
- Everything between the name and the first `##` is the **header**, drawn in the `muted` color. Each source line stays on its own line, so you control exactly where lines break.
- Write the separators yourself. `·` (middle dot) is the Swiss classic; `|` or `/` also work.
- Links in the header keep the muted color but are still clickable.

## Sections

```markdown
## Experience
```

Every `##` starts a section: a bold, uppercase title with a full-width rule under it. A section title is never left alone at the bottom of a page; cvmaker moves it to the next page together with its first lines.

## Entries

An entry is a `###` heading. The text after the **last** `|` is the meta part, usually a date range, set small and flush right:

```markdown
### MegaCorp Industries | Jan 2024 -- Present

*Senior DevOps Engineer*
Leading the migration of legacy monoliths to cloud-native microservices.

- **Infrastructure:** Designed a Kubernetes cluster spanning 3 availability zones.
- **Optimization:** Reduced CI/CD build times by 40%.
```

- The `|` and date are optional: `### Available upon request` works too.
- A `|` inside a link does not split: `### [Foo | Bar](https://x.dev) | 2023` gives the title "Foo | Bar" and the date "2023".
- The title can contain links and formatting: `### [Open Source Utility](https://github.com/x/y) | 2023`.
- `--` becomes an en dash (–), the correct dash for ranges.
- The lines right after an entry title follow it without extra space, so role, description and bullets read as one block. Consecutive entries are separated by `spacing.entry`.
- An entry title is kept together with at least its next two lines across page breaks.

## Line breaks and paragraphs

By default (`hard_wraps: true`):

- **Every new line in the source is a new line in the PDF.**
- **A blank line starts a new paragraph**, with `spacing.block` above it.

This is why `*Senior DevOps Engineer*` and the description under it come out on separate lines without any special syntax. If you prefer standard Markdown, where consecutive lines are joined into one paragraph, set `hard_wraps: false`. You can then force a break with a trailing backslash `\` or `<br>`.

Body paragraphs and list items are justified when `justify: true`. The last line of a paragraph is never stretched, and very loose lines are left ragged instead of being stretched into a row of gaps.

## Lists

```markdown
- **Backend:** Built RESTful APIs serving 10k+ users.
- **Database:** Cut page load latency by 50%.
  - nested items get an en dash
    - and a third level gets a middle dot

1. Numbered lists work too
2. and keep their start number
```

Continuation lines wrap under the text, not under the bullet. A list item can span several source lines; with `hard_wraps: true` each line stays a line.

## Two-column rows (definition lists)

Skills, languages, certificates and similar key–value data use a definition list: the term on one line and the description on the next, starting with `: `.

```markdown
Languages:
: JavaScript, TypeScript, Python, Go

Frameworks:
: React, Next.js, Django

Spoken:
: Turkish (native)
: English (C1)
```

- The term is bold. The first column is as wide as the longest term (at most 35% of the page), so all descriptions line up.
- Several `: ` lines under one term are stacked in the right column.
- Include the colon in the term if you want one; cvmaker doesn't add it.

## Inline formatting

| Markdown | Result |
|---|---|
| `**bold**` | **bold** |
| `*italic*` | *italic* |
| `***both***` | ***bold italic*** |
| `` `code` `` | plain text (no monospace, to keep the page uniform) |
| `~~strike~~` | plain text |
| `[label](https://…)` | clickable label |
| `<https://…>` or a bare `https://…` | clickable URL |
| `<you@example.com>` | clickable `mailto:` link |
| `--` / `---` | – / — |
| `"quotes"` / `'single'` | “quotes” / ‘single’ |
| `&nbsp;` | non-breaking space (keeps two words on one line) |
| `\*` | a literal `*` |

## Other elements

- `#### Subheading`: a bold line inside a section, such as "Selected projects" under Experience.
- `***`: a thin muted divider across the column.
- `<!-- pagebreak -->`: forces a new page. Use it only if automatic breaking puts the split somewhere awkward.
- Blockquotes are rendered as normal text. Code blocks are rendered as plain lines.
- Images (`![](…)`) are ignored. Use the [photo](Photo) setting instead.
- Any other HTML is ignored.

## A complete example

The sample written by `cvmaker init` is the CV shown on the [Home](Home) page. Its source is in [examples/cv.md](https://github.com/obk/cv-maker/blob/main/examples/cv.md).
