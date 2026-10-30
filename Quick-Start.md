# Quick Start

## 1. Create a CV folder

Keep your CV in its own folder, ideally its own (private) git repository:

```sh
cvmaker init my-cv
cd my-cv
```

`init` writes two files:

- `cv.md` is a complete sample CV to overwrite.
- `config.yml` lists every setting, with comments and the default values.

`init` refuses to overwrite existing files.

## 2. Build the PDF

```sh
cvmaker
```

Without arguments, cvmaker reads `cv.md` in the current folder, picks up `config.yml` next to it and writes `cv.pdf`.

## 3. Edit with live preview

```sh
cvmaker watch
```

Open `cv.pdf` in a viewer that reloads changed files: Evince, Okular, Zathura, Skim, SumatraPDF or the VS Code PDF extension. Each save of `cv.md`, `config.yml`, a font file or the photo rebuilds the PDF within a second. If you make a mistake, the error is printed and watching continues; the last good PDF stays in place.

## 4. Make it yours

A minimal CV:

```markdown
# Your Name

Job Title
+1 555 000 0000 · <you@example.com> · [github.com/you](https://github.com/you)

## Experience

### Company | 2022 -- Present

*Role*
What you did, in one line.

- **Impact:** a result with a number in it.

## Skills

Languages:
: Go, TypeScript, SQL
```

Next steps:

- [Writing Your CV](Writing-Your-CV) shows every element you can use.
- [Configuration](Configuration) covers fonts, colors, margins and spacing.
- [Photo](Photo) explains how to add a picture.
