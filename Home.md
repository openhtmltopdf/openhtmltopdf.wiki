Welcome to the openhtmltopdf wiki!

openhtmltopdf renders well-formed XHTML (with a good deal of CSS) to PDF, and can
also produce images through a Java2D output device. The pages below are grouped
by topic. This index is a work in progress — several areas are still thin, so if
a page is missing what you need, the [[Big CSS reference]] and the source are the
next places to look.

## Getting started

- [[Integration Guide]] — add openhtmltopdf to your project and render your first PDF
- [[FAQ - Tips]] — common questions and practical advice
- [[Testing Your PDF Document Output]] — how to verify what you produce
- [[Logging]] — configuring log output
- [[Render limits]] — capping pages, resources, depth and layout work per render

## Fonts &amp; text

- [[Fonts]] — registering and using fonts, kerning
- [[AutoFont]] — automatic font selection
- [[Emoji Support]] — colour emoji rendering
- [[Footnotes]] — CSS paged-media footnotes

## CSS &amp; layout

- [[Big CSS reference]] — supported CSS properties and values (colours, backgrounds, page breaks, …)
- [[Flexbox]] — `display: flex`: supported properties, page breaks and limits (from `1.4.0`)
- [[Custom CSS properties]] — the proprietary `-fs-*` properties
- [[Page features]] — page size, margins and margin boxes
- [[Cut off page support]] — content on horizontally cut-off (overflow) pages
- [[Paginated table carry-over and fragments]] — running carry-over totals and first/last-page control for repeated table headers/footers
- [[Form Controls]] — interactive PDF form fields

## Output &amp; standards

- [[Java2D Image Output]] — rendering to images instead of PDF
- [[Embedding downloadable files]] — attaching files to the PDF
- [[PDF A Standards Compliance]] — producing PDF/A documents
- [[PDF Accessibility (PDF UA, WCAG, Section 508) Support]] — tagged, accessible PDFs

## Plugins

- [Plugins: SVG Images](https://github.com/openhtmltopdf/openhtmltopdf/wiki/Plugins:-SVG-Images) — SVG rendering with Batik
- [Plugins: JFreeChart](https://github.com/openhtmltopdf/openhtmltopdf/wiki/Plugins:-JFreeChart) — charts
- [Plugins: Latex](https://github.com/openhtmltopdf/openhtmltopdf/wiki/Plugins:-Latex) — LaTeX math and content
- [Plugins: 1D 2D Barcode with ZXing](https://github.com/openhtmltopdf/openhtmltopdf/wiki/Plugins:-1D-2D-Barcode-with-ZXing) — barcodes and QR codes
