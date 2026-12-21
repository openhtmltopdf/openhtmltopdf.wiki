## Render limits

`RenderLimits` caps what one render may cost, so that a document can not hold a
render thread forever or exhaust the heap. The defaults suit ordinary documents.
Raise a limit for documents that need more, or lower it for untrusted input:

```java
builder.useRenderLimits(RenderLimits.DEFAULT
    .withMaxPageCount(5_000)
    .withMaxResourceSize(16 * 1024 * 1024)
    .withMaxResourceTime(10_000));
```

Instances are immutable: each `with...` method returns a copy, and every limit must
be positive. The same builder method exists on `PdfRendererBuilder` and
`Java2DRendererBuilder`.

| Limit | Default | Past the limit |
|---|---|---|
| `maxPageCount` | 100,000 | `LimitExceededException`. Shadow pages (`-fs-max-overflow-pages`) count too. |
| `maxResourceSize` | 128 MiB | The resource fails to load like a missing one. |
| `maxResourceTime` | 60,000 ms | The resource fails to load. Counts connecting, headers, redirects and the body. |
| `maxImagePixels` | 2<sup>28</sup> | The image fails to load. Checked from the image header before decoding. Java2D also does not scale an image in memory past it. |
| `maxPageImagePixels` | 2<sup>27</sup> | Java2D page images only: `LimitExceededException`. |
| `maxDocumentDepth` | 256 | `LimitExceededException`. Also applies to documents passed with `withW3cDocument`. Layout boxes may nest a third deeper. |
| `maxLayoutRetries` | 100,000 (or 10 per box, if more) | Boxes keep their first layout, so a page break may fall where the document asks to avoid it. A warning is logged. |
| `maxLayerNameLength` | 1,024 | The `@layer` rule is dropped. |
| `maxLeaderLength` | 10,000 | `leader()` stops repeating. |
| `maxBackgroundTiles` | 250,000 | The background is not drawn. |
| `maxOpacityGroupPixels` | 32M | Java2D only: the group is painted directly at its opacity. |
| `maxTriangulatedPoints` | 512 | The image-map link uses the bounding box of the polygon. |

`maxImagePixels`, `maxResourceTime`, `maxDocumentDepth` and `maxLayoutRetries` are
new in 1.3.0.

### Stack size

Style and layout recurse with the nesting of the document. With the default depth
limit a thread needs the usual 1 MB stack. If you render on threads with a smaller
stack, such as 512 KB, lower `maxDocumentDepth` to about 150.

### Other fixed limits

These are not configurable:

- CSS nesting (functions, `calc()`, selectors, `@layer` blocks) deeper than 64 drops
  the declaration or rule. A `:has()` inside a `:has()` is invalid, as in Selectors 4.
- A `var()` value expands to at most 128K characters.
- `tab-size` is at most 100. Roman counters outside 1–3999 are shown as decimal.
- HTTP redirects: at most 5, never to another scheme, and each one is checked by the
  access controllers like the original URI.
- `file:` URIs only open regular files, not devices, pipes or directories.
- SVG: `<use>` copies, dash counts and raster image sizes are capped, and resources an
  SVG loads go through the user agent with its access control and limits.
- LaTeX: macro expansion and nesting are capped. A user-defined macro called with an
  argument without braces is refused.
- Charts are capped at 2,000 data items, barcodes at 4,000 pixels a side.

See also the [[Integration Guide]] for access control and the HTTP client.
