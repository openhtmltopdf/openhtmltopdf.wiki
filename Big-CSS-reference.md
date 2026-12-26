Hopefully, this page will expand to include descriptions of all CSS properties we support.

**New in `1.2.0`** ([#310](https://github.com/openhtmltopdf/openhtmltopdf/pull/310)): the units `ch`, `vw`, `vh`, `vmin`, `vmax`; `calc()`, `min()`, `max()`, `clamp()`; hex colors with alpha and `color-mix()`; the selectors `:is()`, `:where()`, `:not()` with a list, `:has()`, `:nth-child(An+B of S)` and the `~` combinator; `<style>` in the body; logical properties; `aspect-ratio`; `text-shadow`; `radial-gradient()` and the repeating gradients; `translate`, `rotate` and `scale`; strings as list markers; `text-decoration-style` and `-thickness`; `width: fit-content | min-content | max-content`; `text-overflow: ellipsis`. Each is described below.

## Colors

A color value (used by `color`, `background-color`, `border-color`, and anywhere
else a color is accepted) may be written as any of:

+ A named color (`red`, `rebeccapurple`, …) or `transparent`.
+ A hex color of 3 or 6 hex digits: `#f00`, `#ff0000`; from version `1.2.0` also
  with alpha, of 4 or 8 digits: `#f008`, `#ff000080`.
+ `rgb(...)` / `rgba(...)`.
+ `hsl(...)` / `hsla(...)` — [added in [#151](https://github.com/openhtmltopdf/openhtmltopdf/pull/151)].
+ `cmyk(...)` for direct CMYK output.
+ `color-mix(in <space>, <color> [<percentage>], <color> [<percentage>])`, from version `1.2.0` (see below).

### Alpha / transparency

`rgba()` and `hsla()` (and the optional 4th argument of `rgb()` / `hsl()`) carry
an **alpha** channel, so colors can be semi-transparent — on text, backgrounds,
and both filled and stroked (dashed/dotted) borders. Overlapping translucent
content is blended. Added in [#189](https://github.com/openhtmltopdf/openhtmltopdf/pull/189).

The alpha argument is either a number from `0` (fully transparent) to `1` (fully
opaque), or a percentage `0%`–`100%`.

> Tip: for viewers that color-manage output, add an sRGB `OutputIntent`
> (`PdfRendererBuilder.useColorProfile(...)`) so translucent colors display the
> same way a browser shows the equivalent HTML.

### `color-mix()`

From version `1.2.0`. Mixes two colors in one of the color spaces `srgb`, `srgb-linear`, `oklab` and `oklch` (as CSS Color 5 says: premultiplied by alpha, `oklch` mixes the hue the shorter way round). Without percentages the colors are mixed half and half; one percentage gives the other color the rest. Percentages adding up to less than `100%` make the result that much transparent. The colors must be known when the CSS is read: `currentColor` and `var()` inside `color-mix()` are not supported.

````css
.tint  { background: color-mix(in oklab, #3b82f6 60%, white); }
.faint { background: color-mix(in srgb, #0a0 30%, transparent); }
````

### `hsl()` / `hsla()` details

+ The **hue** is a number (degrees) or an angle with a unit: `deg`, `rad` or
  `grad`. It wraps around, so `-90` and `270` are the same hue.
+ **Saturation** and **lightness** are percentages (or bare numbers read as
  percentages); values outside `0%`–`100%` are clamped.
+ Both the legacy comma syntax and the modern space syntax are accepted, and the
  alpha may be given as a 4th value.

### Syntax description

| Function | Syntax |
| -------- | ------ |
| `rgb()` / `rgba()` | `rgb(<0-255>, <0-255>, <0-255>)` with an optional 4th alpha argument (`0`–`1` or `0%`–`100%`) |
| `hsl()` / `hsla()` | `hsl(<hue>, <saturation%>, <lightness%>)` where hue is a number or `deg`/`rad`/`grad` angle, plus an optional 4th alpha argument |
| `cmyk()` | `cmyk(<c>, <m>, <y>, <k>)` with each component `0`–`1` |

### Examples

````css
h1     { color: hsl(210, 65%, 30%); }         /* legacy comma syntax          */
h2     { color: hsl(3.6rad 65% 30%); }        /* modern syntax, radian hue    */
mark   { background-color: rgba(255, 235, 0, 0.35); }   /* translucent highlight */
.faded { color: hsla(0, 0%, 0%, 50%); }       /* 50% black                    */
.note  { border: 2px dashed rgb(200, 30, 30, 0.5); }    /* translucent border  */
````

## Background properties

+ The following background properties are supported: `background-color`, `background-image`, `background-repeat`, `background-attachment`, `background-position`, `background-size` and the shorthand `background` property.
+ Not supported are `background-origin` and `background-clip`.
+ As of version 1.0.7, `background-attachment` will only support the `scroll` value.
+ Also [as of version 1.0.7](https://github.com/danfickle/openhtmltopdf/pull/650), all background properties except `background-color` and the shorthand `background` accept a comma separated list.
+ The `background` shorthand property also does not accept a background size. Therefore, it is recommended to use the primitive properties rather than the shorthand `background` property.
+ Background properties can be used in `@page` at-rules.
+ `linear-gradient(...)` can be used as an image (support of the standard is pretty complete); from version `1.2.0` also `radial-gradient(...)`, `repeating-linear-gradient(...)` and `repeating-radial-gradient(...)`, see [Gradients](#gradients). `conic-gradient(...)` is not supported.
+ As of version `1.1.64`, an SVG can be used as a background image and stays vector art. This needs the SVG plugin to be registered — see [Plugins: SVG Images](https://github.com/openhtmltopdf/openhtmltopdf/wiki/Plugins:-SVG-Images#svg-as-a-css-image) for the details, including data URIs and how an SVG without a size of its own is sized.

### Issues
+ Background images are currently not cached between elements so will be fetched and embedded multiple times if required.
+ When using repeating background images, a PDF instruction is included for each image iteration, so be careful not to use too small images. This does not apply to SVG backgrounds as of version `1.1.64`: the artwork is drawn once and stamped for each tile.

### Syntax description

| Property | Syntax |
| -------- | ------ |
| `background-color` | Any [color value](#colors) — named, hex, `rgb()`/`rgba()`, `hsl()`/`hsla()`, `cmyk()` or `transparent` |
| `background-image` | One or more `url(...)` or gradient values separated by commas or `none`. A `url(...)` may point at a raster image, or (from version `1.1.64`, with the SVG plugin registered) at an SVG, either as a `.svg` file or as an `image/svg+xml` data URI |
| `background-repeat` | One or more of `repeat`, `repeat-x`, `repeat-y` or `no-repeat` separated by commas |
| `background-attachment` | One or more of `scroll`. `fixed` is removed and not supported as of version 1.0.7. |
| `background-position` | One or more of the two value syntax where first is x and second is y. Valid values for x include `left`, `center`, `right` and `auto`. For y they include `top`, `center`, `bottom` and `auto`. A percentage or length (`px`, `cm`, etc) can also be used for x and y. If only one value is supplied the other (y unless the first is `top` or `bottom`) is assumed to be `center`. Negative values are not allowed and the four value relative syntax is not supported. |
| `background-size` | One or more two value syntax where first is width and second is height. Alternatively `cover`, `contain` or `auto` keywords. Both width and height may be specified as percentage , length or `auto` (which preserves aspect ratio). If only one value is specified, the other is `auto`. |
| `background` | Color followed by image, repeat, attachment and position. If a value is left out it is reset to the initial default for that property. |

### Examples

````css
div {
  /* Mutiple images are supported as of version 1.0.7. */
  background-image: url(images/cat.png), url(images/flyingsaucer.png);
  background-repeat: no-repeat;
  background-position: left, right;
  background-attachment: scroll;
  background-size: cover, 25% 70%;
}
div.lg {
  background-image: linear-gradient(to top, red, green, blue);
}
````

### Developer notes
Background properties are validated and cleaned up in these classes:
+ `com.openhtmltopdf.css.parser.property.PrimitiveBackgroundPropertyBuilders` in core
+ `com.openhtmltopdf.css.parser.property.BackgroundPropertyBuilder` in core

CSS property values after validation are fetched through `com.openhtmltopdf.css.style.CalculatedStyle.getBackgroundImages()` in core. Use your IDE's references function to follow usage. This section on background properties is referenced in the code at `com.openhtmltopdf.util.WebDocLocations.CSS_BACKGROUND_PROPERTIES` in core.
## Gradients

`linear-gradient()`, and from version `1.2.0` `radial-gradient()`, `repeating-linear-gradient()` and `repeating-radial-gradient()`, can be used as background images.

+ `radial-gradient()` takes a shape (`circle` or `ellipse`), a size (`closest-side`, `farthest-side`, `closest-corner`, `farthest-corner`, or lengths and percentages: one for a circle, two for an ellipse) and a position after `at` (like a `background-position` of one or two values), then the color stops. The default is an ellipse of size `farthest-corner` at the center.
+ The repeating gradients repeat their color stops over the box.
+ A color stop may have two positions: `red 0 30%` is red from 0 to 30%.
+ Since `1.2.0`, a `linear-gradient()` without a direction runs to the bottom, as in browsers; before, it drew nothing. A color stop with two positions made the whole document fail with a `NullPointerException`.
+ Not supported: alpha in color stops (a warning is logged), `conic-gradient()`, interpolation color spaces (`in oklab`).

````css
.spot    { background-image: radial-gradient(circle at top left, #c00, #fc0, #00c); }
.rings   { background-image: repeating-radial-gradient(circle, #c00 0 6px, #fff 6px 12px); }
.stripes { background-image: repeating-linear-gradient(45deg, #fc0 0 8px, #333 8px 16px); }
````

## Units

From version `1.2.0`, besides `px`, `em`, `ex`, `rem`, `%`, `cm`, `mm`, `in`, `pt` and `pc`:

+ `ch`: the advance of the character `0` in the element's font.
+ `vw`, `vh`, `vmin`, `vmax`: 1% of the width, the height, the smaller or the larger of the viewport. In paged media the viewport is the page area (inside the margins) of the first page.

## calc(), min(), max(), clamp()

From version `1.2.0`, lengths may be written as `calc()`, `min()`, `max()` and `clamp()`, nested in each other, with `+`, `-`, `*`, `/` and parentheses, mixing units and percentages: `width: calc((100% - 40px) / 3)`, `padding: clamp(4px, 2vw, 16px)`. Percentages are resolved against what the property's percentages refer to, during layout. A `var()` inside works too. An expression that results in a number (`line-height: calc(1.2 * 1.25)`) is evaluated when the CSS is read. Adding a number to a length, or multiplying two lengths, makes the declaration invalid, as in browsers.

## Selectors

From version `1.2.0` the following selectors are supported in addition to those of CSS 2.1:

| Selector | Meaning |
| -------- | ------- |
| `:is(A, B)`, `:matches(A, B)` | Matches any of the selectors. Takes the specificity of the most specific. |
| `:where(A, B)` | Like `:is()`, but adds no specificity. |
| `:not(A, B)` | Matches what none of the selectors match. |
| `:has(> A, + B, ~ C, D)` | Matches an element with a child, next sibling, later sibling or descendant that matches. |
| `:nth-child(An+B of S)` | Counts only the siblings matching `S`. |
| `A ~ B` | `B` after a sibling `A`. |

The arguments are complex selectors (with combinators). Pseudo-elements and dynamic pseudo-classes such as `:hover` inside them are not supported.

## Style elements in the body

From version `1.2.0`, `<style>` and `<link rel="stylesheet">` elements in the body are applied to the whole document, as browsers do, in document order. Before, only those in the head were read, and a `<style>` in the body was printed as text. Style elements inside `<svg>` and `<math>` stay with those plugins.

## Logical properties

`padding-inline-start/-end` and `margin-inline-start/-end` exist since `1.1.127`. From version `1.2.0` also:

+ Inline direction (left and right, swapped in right-to-left text): `margin-inline`, `padding-inline`, `inset-inline`, `inset-inline-start/-end`, `border-inline`, `border-inline-start/-end`, and their `-width`, `-style` and `-color` longhands.
+ Block direction (top and bottom, as there is no `writing-mode`): `margin-block(-start/-end)`, `padding-block(-start/-end)`, `inset-block(-start/-end)`, `border-block(-start/-end)` and their longhands.
+ `inset`: `top`, `right`, `bottom` and `left` in one, like `margin`.

A logical property and the physical property it maps to share one value: whichever comes later in the cascade wins.

## aspect-ratio

`aspect-ratio: auto | <ratio> | auto <ratio>` (not inherited, initial `auto`), from version `1.2.0`. A ratio is a number or `width / height`. A block with an auto height gets the height the ratio and its width ask for, but no less than its content needs; the ratio is of the box `box-sizing` names. For an image the ratio replaces its own; with `auto <ratio>` the image's own ratio wins.

## font-kerning

`font-kerning: auto | normal | none` (inherited, initial `auto`), from version `1.1.101`. `normal` kerns, `none` does not, and `auto` follows `PdfRendererBuilder.useFontKerning` (off by default). See [Fonts › Kerning](https://github.com/openhtmltopdf/openhtmltopdf/wiki/Fonts#kerning) for which fonts are kerned.

## image-orientation

`image-orientation: from-image | none` (inherited, initial `from-image`), from version `1.1.125`. With `from-image`, JPEG images (and PNG images from version `1.3.2`) are turned and mirrored as their EXIF orientation says, as in browsers: a photo taken in portrait shows upright, and its width and height are those of the upright image. `none` shows the image as stored. Applies to `<img>`, background images and `list-style-image`, in PDF and Java2D output. In a PNG the orientation is read from the `eXIf` chunk, which must come before the image data ([#329](https://github.com/openhtmltopdf/openhtmltopdf/pull/329)). Other formats are shown as stored. That includes WebP, as in Chrome (Safari turns WebP images). Before `1.1.125` the EXIF orientation was ignored, as with `none` ([#82](https://github.com/openhtmltopdf/openhtmltopdf/issues/82)).

## object-fit, object-position

`object-fit: fill | contain | cover | none | scale-down` (not inherited, initial `fill`) and `object-position` (not inherited, initial `50% 50%`), from version `1.1.129` ([#309](https://github.com/openhtmltopdf/openhtmltopdf/pull/309)). They size and place the content of an `<img>` within its content box, as in browsers. Content that sticks out of the box (`cover`, `none`, or an `object-position` that moves it out) is clipped to the content box. `object-position` is written like a single `background-position`: keywords, percentages and lengths, with one or two values.

+ Applies to raster images, in PDF and Java2D output, and to PDF pages in `<img>` (PDF output).
+ For a PDF page, `fill` keeps the earlier behaviour: in a box of another shape the page keeps its aspect ratio and sits at the top left. It is not stretched. Use `contain` to center it.
+ Not supported: SVG in `<img>` (it scales by its own `viewBox` and `preserveAspectRatio`), and the three- and four-value syntax (`right 10px top 5px`).

````css
img.thumbnail { width: 120px; height: 120px; object-fit: cover; }
img.page { width: 100%; height: 10cm; object-fit: contain; object-position: top; }
````

## box-shadow

`box-shadow: none | <shadow>#` (not inherited). Each shadow is `offset-x offset-y [blur] [spread] [color]`; without a color it is the text's color. The first shadow is on top. A shadow is only painted outside the border box, so it does not show through a transparent background.

````css
.card { border-radius: 8px; box-shadow: 0 1px 3px rgba(0, 0, 0, 0.3), 0 8px 20px rgba(0, 0, 0, 0.2); }
````

+ Shadows without a blur are supported from version `1.1.93` ([#229](https://github.com/openhtmltopdf/openhtmltopdf/pull/229)).
+ Shadows with a **blur** are supported from version `1.5.0` ([#333](https://github.com/openhtmltopdf/openhtmltopdf/pull/333)). Before, they were left out. In a PDF they are drawn without a bitmap, so they stay smooth at any zoom. Boxes of the same size, corners and blur share the data of the shadow, some 2 to 4 KB.
+ Also from `1.5.0`, the rounded corners of a shadow grow and shrink with its spread, as in browsers.
+ PDF/A-1 forbids transparency: there, shadows with a blur are left out and a warning is logged. PDF/A-2 and PDF/A-3 allow them.
+ Not supported: `inset` shadows, which are not painted.

`filter: blur()` is not supported: PDF has no blur, so the content would have to be turned into an image.

## text-decoration-style, text-decoration-thickness

From version `1.2.0`. `text-decoration-style: solid | double | dotted | dashed | wavy` and `text-decoration-thickness: auto | from-font | <length> | <percentage>` (a percentage is of `1em`), both not inherited. The `text-decoration` shorthand sets them too, and resets them when it leaves them out: `text-decoration: underline wavy #c00 2px`. Not supported: `text-decoration-skip-ink` (the line is drawn through descenders).

## text-overflow

`text-overflow: clip | ellipsis` (not inherited, initial `clip`), from version `1.2.0`. With `ellipsis`, a line wider than its block, when the block's `overflow` is not `visible`, is cut so that its text and `…` fit; the text after the cut is left out (also of the PDF's text). Usually with `white-space: nowrap; overflow: hidden`. Inline images and inline blocks after the cut are clipped, not removed. Only left-to-right lines are cut.

Also from `1.2.0`, `white-space: nowrap` keeps a line whole across inline elements: before, the text after an element such as `<b>` could move to a new line.

## text-shadow

`text-shadow: none | <shadow>#` (inherited), from version `1.2.0`. Each shadow is `offset-x offset-y [blur] [color]`; without a color it is the text's color. The first shadow is on top. The shadows are copies of the text drawn below it; in tagged PDF (PDF/UA) they are artifacts, so the text is not read or extracted twice. Blur is not supported (unlike for [`box-shadow`](#box-shadow)): the shadow is drawn sharp.

## Transforms: translate, rotate, scale

From version `1.2.0` the individual transform properties `translate: <x> [<y>]`, `rotate: <angle>` (or `z <angle>`) and `scale: <x> [<y>]` (numbers or percentages) are supported. They apply before `transform`, in that order. 3D values (a third value, rotation around `x` or `y`) are not supported.

Also from `1.2.0`: `translate(x)` in `transform` moves along x only (it used to move along y by the same amount); a percentage in `translate()` is of the height for y; and `transform-origin` and the percentages of translations are of the border box, not the margin box, which moved boxes with a margin.

## Lists: string markers

From version `1.2.0` a string is a valid `list-style-type` and in the `list-style` shorthand: `list-style-type: "→ "` makes that text the marker, as it is. Before, a string was drawn as a disc.

## width: fit-content, min-content, max-content

From version `1.2.0`, `width` takes `fit-content`, `min-content` and `max-content`. The box shrinks to its content like a float: `min-content` to the widest word or unbreakable piece, `max-content` to the content without line breaks, `fit-content` to the content but no wider than the available width. A block in the flow then centers with `margin: 0 auto` and sits at the right in right-to-left text. For tables they behave like `auto`. Not supported in `min-width` and `max-width`.

## Flexbox

`display: flex` and `inline-flex`, from version `1.4.0`: see [[Flexbox]].

## Page breaks: `break-before`, `break-after`, `break-inside`

From version `1.1.107` ([#272](https://github.com/openhtmltopdf/openhtmltopdf/issues/272)) the CSS Fragmentation properties are supported. The CSS 2 `page-break-*` properties keep working: as in the specification, they are shorthands that set the matching `break-*` property, so whichever of the two spellings comes later in the cascade wins.

| Property | Values | Initial | Inherited |
|---|---|---|---|
| `break-before`, `break-after` | `auto` \| `avoid` \| `always` \| `page` \| `left` \| `right` \| `avoid-page` \| `column` \| `avoid-column` | `auto` | no |
| `break-inside` | `auto` \| `avoid` \| `avoid-page` \| `avoid-column` | `auto` | **yes** (see below) |
| `page-break-before`, `page-break-after` | `auto` \| `always` \| `avoid` \| `left` \| `right` — `always` sets `page` | | |
| `page-break-inside` | `auto` \| `avoid` | | |

+ `page` and `always` force a page break. `left` / `right` force one or two breaks so the box starts on a left / right page; the first page is a right page.
+ `avoid` and `avoid-page` avoid a page break. `avoid-column` only concerns columns and does not avoid page breaks.
+ `column` forces a column break inside a multi-column container and is ignored elsewhere. Avoiding breaks inside multi-column containers is not supported.
+ **`break-inside` inherits**, unlike in the specification, because `page-break-inside` always did in this project: an `avoid` on a `tbody` or a list also applies to its rows and items. Set `auto` on the children to stop that.
+ *Since `1.2.2`* ([#313](https://github.com/openhtmltopdf/openhtmltopdf/pull/313)): `avoid` also works inside a box that was moved to the next page as a whole, e.g. a table moved because its first row did not fit, or a `div` moved by `orphans`. Before, `avoid` was ignored for everything inside the moved box.
+ Not supported: `recto`, `verso`, `region`, `all`.

````css
h2 { break-before: page; break-after: avoid; }
figure, tr { break-inside: avoid; }
````

### A block that avoids breaks but is taller than a page

`break-inside: avoid` on a box that does not fit on the rest of the page moves it to the next page, even when it is taller than a whole page and is split there anyway. Chrome does the same, and the specification allows it, so the current page can be left almost empty ([#269](https://github.com/openhtmltopdf/openhtmltopdf/issues/269)). CSS has no "avoid only if it fits a page". The alternatives:

+ [`-fs-page-break-min-height`](https://github.com/openhtmltopdf/openhtmltopdf/wiki/Custom-CSS-properties#-fs-page-break-min-height-15cm) instead of `avoid`: the box moves only when less than that length would show on the current page, and a long box splits in place. The property inherits, so reset it to `0` on the children (openhtmltopdf only):
  ````css
  tbody.group { -fs-page-break-min-height: 3cm; }
  tbody.group tr { -fs-page-break-min-height: 0; }
  ````
+ Keep only the first few rows together, which behaves the same in browsers but never moves a short group as a whole:
  ````css
  tbody.group tr { break-inside: avoid; }
  tbody.group tr:nth-child(-n+2) { break-after: avoid; }
  ````

The values are validated in `com.openhtmltopdf.css.parser.property.PrimitivePropertyBuilders` (`BreakBefore`, `BreakAfter`, `BreakInside` and the legacy `PageBreak*` shorthands) and read through `CalculatedStyle.isForcePageBreakBefore()`, `isForcePageBreakAfter()` and `isAvoidPageBreakInside()` in core.
