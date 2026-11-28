Hopefully, this page will expand to include descriptions of all CSS properties we support.

## Colors

A color value (used by `color`, `background-color`, `border-color`, and anywhere
else a color is accepted) may be written as any of:

+ A named color (`red`, `rebeccapurple`, …) or `transparent`.
+ A hex color, either 3 or 6 hex digits: `#f00`, `#ff0000`. (4- and 8-digit hex
  with alpha is **not** supported — use `rgba(...)` / `hsla(...)` for alpha.)
+ `rgb(...)` / `rgba(...)`.
+ `hsl(...)` / `hsla(...)` — [added in [#151](https://github.com/openhtmltopdf/openhtmltopdf/pull/151)].
+ `cmyk(...)` for direct CMYK output.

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
+ The `linear-gradient(...)` function can be used as an image (support of the standard is pretty complete). There is no support for other gradients.
+ As of version `1.1.64`, an SVG can be used as a background image and stays vector art. This needs the SVG plugin to be registered — see [Plugins: SVG Images](https://github.com/openhtmltopdf/openhtmltopdf/wiki/Plugins:-SVG-Images#svg-as-a-css-image) for the details, including data URIs and how an SVG without a size of its own is sized.

### Issues
+ Background images are currently not cached between elements so will be fetched and embedded multiple times if required.
+ When using repeating background images, a PDF instruction is included for each image iteration, so be careful not to use too small images. This does not apply to SVG backgrounds as of version `1.1.64`: the artwork is drawn once and stamped for each tile.

### Syntax description

| Property | Syntax |
| -------- | ------ |
| `background-color` | Any [color value](#colors) — named, hex, `rgb()`/`rgba()`, `hsl()`/`hsla()`, `cmyk()` or `transparent` |
| `background-image` | One or more `url(...)` or `linear-gradient(...)` values separated by commas or `none`. A `url(...)` may point at a raster image, or (from version `1.1.64`, with the SVG plugin registered) at an SVG, either as a `.svg` file or as an `image/svg+xml` data URI |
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
## font-kerning

`font-kerning: auto | normal | none` (inherited, initial `auto`), from version `1.1.101`. `normal` kerns, `none` does not, and `auto` follows `PdfRendererBuilder.useFontKerning` (off by default). See [Fonts › Kerning](https://github.com/openhtmltopdf/openhtmltopdf/wiki/Fonts#kerning) for which fonts are kerned.

## image-orientation

`image-orientation: from-image | none` (inherited, initial `from-image`), from version `1.1.125`. With `from-image`, JPEG images are turned and mirrored as their EXIF orientation says, as in browsers: a photo taken in portrait shows upright, and its width and height are those of the upright image. `none` shows the image as stored. Applies to `<img>`, background images and `list-style-image`, in PDF and Java2D output. Only JPEG files are read for an orientation. Before `1.1.125` the EXIF orientation was ignored, as with `none` ([#82](https://github.com/openhtmltopdf/openhtmltopdf/issues/82)).

## object-fit, object-position

`object-fit: fill | contain | cover | none | scale-down` (not inherited, initial `fill`) and `object-position` (not inherited, initial `50% 50%`), from version `1.1.129` ([#309](https://github.com/openhtmltopdf/openhtmltopdf/pull/309)). They size and place the content of an `<img>` within its content box, as in browsers. Content that sticks out of the box (`cover`, `none`, or an `object-position` that moves it out) is clipped to the content box. `object-position` is written like a single `background-position`: keywords, percentages and lengths, with one or two values.

+ Applies to raster images, in PDF and Java2D output, and to PDF pages in `<img>` (PDF output).
+ For a PDF page, `fill` keeps the earlier behaviour: in a box of another shape the page keeps its aspect ratio and sits at the top left. It is not stretched. Use `contain` to center it.
+ Not supported: SVG in `<img>` (it scales by its own `viewBox` and `preserveAspectRatio`), and the three- and four-value syntax (`right 10px top 5px`).

````css
img.thumbnail { width: 120px; height: 120px; object-fit: cover; }
img.page { width: 100%; height: 10cm; object-fit: contain; object-position: top; }
````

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
