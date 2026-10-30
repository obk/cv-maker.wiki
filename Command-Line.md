# Command Line

```
cvmaker [flags] [cv.md]         same as build
cvmaker build [flags] [cv.md]   write the PDF next to the input
cvmaker watch [flags] [cv.md]   rebuild whenever the CV, config or assets change
cvmaker init  [dir]             create cv.md and config.yml to start from
cvmaker version
cvmaker help
```

## Flags

`build` and `watch` accept these, before or after the file name:

| Flag | Default | Description |
|---|---|---|
| `-o <file>` | input name with `.pdf` | Output path. The folder must exist. |
| `-c <file>` | `config.yml` or `config.yaml` next to the input | Config file. Without one, defaults and front matter are used. |

## `build`

```sh
cvmaker                                  # cv.md -> cv.pdf
cvmaker resume.md                        # resume.md -> resume.pdf
cvmaker build cv.md -o out/alex.pdf
cvmaker cv.de.md -c config.de.yml
```

- Without a file name, `cv.md` in the current folder is used.
- The PDF is written to a temporary file and renamed into place, so a viewer never sees a half-written file and a failed build leaves the previous PDF untouched.
- On success it prints `wrote <file>` and exits with 0; on error it prints `cvmaker: <message>` and exits with 1.

## `watch`

```sh
cvmaker watch
cvmaker watch cv.md -o preview.pdf
```

Builds once, then rebuilds whenever one of these changes:

- the CV file,
- the config file,
- font files listed under `font.files`,
- the photo.

Changes are detected by polling about twice a second, which works the same on every OS and on network drives. Errors are printed with a timestamp and watching continues. Stop it with `Ctrl+C`.

## `init`

```sh
cvmaker init            # in the current folder
cvmaker init my-cv      # creates the folder if needed
```

Writes a sample `cv.md` and a fully commented `config.yml`. If either file already exists it stops and writes neither.

## `version`

Prints the version, for example `cvmaker v0.1.0`. A plain `go build` from a source checkout prints `dev`; `make build` uses the git tag.
