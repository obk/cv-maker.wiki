# Photo

Whether to include a photo depends on where you apply. In Germany, Austria, Switzerland, Turkey and much of Asia it is common; in the US, UK, Canada and Australia it is usually left out to avoid bias. By default cvmaker adds no photo.

## Adding one

```yaml
photo:
  path: photo.jpg
  size: 28          # mm, the photo is square
  shape: circle     # square, rounded or circle
  position: right   # right or left
```

`path` is relative to `config.yml`, or to the CV when set in front matter.

## How it is placed

- The photo sits at the top of the page, on the side given by `position`. The name and header lines use the rest of the width, with a small gap.
- It is scaled to **cover** the square and cropped to the center. A portrait photo loses a little at the top and bottom; a landscape photo loses a little at the sides. If the crop cuts off your head, crop the photo yourself first.
- The first section starts below whichever is taller, the photo or the header text.

| `shape` | Result |
|---|---|
| `square` | Hard corners, the most Swiss choice |
| `rounded` | Corners rounded by 12% of the size |
| `circle` | Circular crop |

## Image formats

| Format | Notes |
|---|---|
| JPEG | Embedded as is: no quality loss, smallest file. Preferred. |
| PNG | Any bit depth or color mode. Converted to 8-bit RGBA first; transparency is kept. |
| Others (HEIC, WebP, GIF, …) | Not supported; convert to JPEG first. |

A 600×600 px JPEG is plenty: at 28 mm that is over 500 dpi. Larger images only make the PDF bigger.

```sh
# e.g. with ImageMagick: square crop from the center, 600 px, quality 85
magick photo.heic -gravity center -crop 1:1 -resize 600x600 -quality 85 photo.jpg
```

## Keeping a version without the photo

Put the photo in the front matter of only the CV that needs it, or override it to nothing:

```markdown
---
photo:
  path: ""
---
```
