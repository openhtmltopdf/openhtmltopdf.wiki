## Notes on fonts for PDF document generation

+ Embedded fonts must be TrueType (.ttf).
+ OpenType fonts are not supported due to PDF-BOX not supporting them.
+ Italic font style (italic) and bold font weights may be emulated if a font is not provided for bold and/or italic versions. The emulation is achieved by stroking/stretching the normal font version. This may or may not provide acceptable results. The small-caps font variant is not emulated.
+ If the correct style, weight or variant is not found, and can't be emulated (eg. going from a bold font to normal weight) a closest match will be used.
+ Comma separated font fallback is supported. This can be useful for example with mixed language text. When no PDF/A conformance is required a final fallback serif PDF built-in font will be used.
+ If no glyph is found for a character in any of the specified fonts (plus serif) the behavior is as follows. Control character codes will be ignored, whitespace characters will be replaced with the space character and any other character will be replaced with the replacement character (# by default).
+ PDF has built in fonts (serif, sans-serif, monospace). The fonts only support a basic Western European character set and it is now usually recommended that you embed fonts that you wish to use. Setting PDF/A conformance will stop these fonts being used and an embedded font must be provided and set on the body element.
+ [Google Fonts](https://fonts.google.com/) is a good source of open-source fonts, especially the [noto family](https://www.google.com/get/noto/).
+ Relative font weights (bolder, etc) are not implemented.
+ Symbol fonts such as FontAwesome can be used, but may need tweeks (such as removing ````font-face```` imports other than TrueType) to their associated CSS files to get working.
+ Embedded fonts are subset by default. This is typically the correct behavior, except for fonts used with form controls. You can avoid subsetting by using the ````-fs-font-subset: complete-font```` property in a ```@font-face``` block or programatically by setting the subset parameter to false.
+ The ````font-family```` property is inherited. Therefore, you have to be very careful to make sure that form controls do not inherit a subset font.
+ Fonts may be added for embedding via CSS ```@font-face``` blocks or programatically via the builder.
+ A font metrics cache can be specified with the builder. This will mean that if the font metrics are in the cache and a fallback font is not needed that the font will not be loaded. The font metrics value is immutable and thread safe so a multi-thread cache may be used.

## Programatically adding fonts

````java
// Uses the shorthand method, assumes normal weight and style and subset set to true.
builder.useFont(new File("/path-to-fonts/fonts/JustAnotherHand.ttf"), "hand");

// Longhand method
builder.useFont(new File("/path-to-fonts/fonts/NotoNaskhArabic-Bold-Italic.ttf"), "arabic-bold-italic", 700, FontStyle.ITALIC, /* subset: */ true);

// Use a font metrics cache to avoid loading fallback fonts each run.
builder.useCacheStore(CacheStore.PDF_FONT_METRICS, cache);
````
## CSS font embedding example

This example shows using all four of the Noto Serif (by Google) font types:
````html
<html>
<head>
<style>
@font-face {
  font-family: 'noto';
  /* Note: No trailing format tag is allowed. */
  src: url(fonts/NotoSerif-Regular.ttf);
  font-weight: normal;
  font-style: normal;	
}
@font-face {
  font-family: 'noto';
  src: url(fonts/NotoSerif-Bold.ttf);
  font-weight: bold;
  font-style: normal;	
}
@font-face {
  font-family: 'noto';
  src: url(fonts/NotoSerif-BoldItalic.ttf);
  font-weight: bold;
  font-style: italic;	
}
@font-face {
  font-family: 'noto';
  src: url(fonts/NotoSerif-Italic.ttf);
  font-weight: normal;
  font-style: italic;	
}

.noto {
  font-family: 'noto', serif;
}
.bold {
  font-weight: bold;
}
.italic {
  font-style: italic;	
}
</style>
</head>
<body>
<p class="noto">Regular Noto Font</p>
<p class="noto bold">Bold Noto Font</p>
<p class="noto italic">Italic Noto Font</p>
<p class="noto italic bold">Bold Italic Noto Font</p>
</body>
</html>
````

## SVG fonts
+ Currently, if using the SVG support plugin, all fonts from ```@font-face``` blocks will be **additionally** loaded for use by the SVG graphics.
+ Programatically added fonts are also handed to the SVG plugin by `PdfRendererBuilder`. Fonts added as a ```File``` have been passed on for a long time; fonts added as a stream (```useFont(FSSupplier<InputStream>, ...)```) were silently ignored by SVG until version `1.1.61` ([#23](https://github.com/openhtmltopdf/openhtmltopdf/issues/23)) — before that the content fell back to a default font.
+ A stream supplier that feeds both the document and SVG content is asked for a stream **once per consumer**, so it must be able to produce a fresh stream on each call.
+ `Java2DRendererBuilder` does not pass programatically added fonts to the SVG plugin — with the Java2D output device, use ```@font-face``` for SVG fonts.

## MathML fonts
+ If using the MathML support plugin, fonts specified in any ```math``` element's ```font-family``` style and provided by ```@font-face``` blocks will be **additionally** loaded for use by MathML objects.
+ As with SVG (above), `PdfRendererBuilder` also passes programatically added fonts to the MathML plugin, streams included from version `1.1.61`.
+ It is recommended that the STIX fonts package be used for MathML objects. [Download STIX fonts in TrueType format](https://github.com/danfickle/openhtmltopdf/issues/161#issuecomment-365844595).

## Kerning
Available from version `1.1.101` ([PR#261](https://github.com/openhtmltopdf/openhtmltopdf/pull/261)).

Pair kerning moves the glyphs of pairs like `AV` or `To` closer together (or apart). Kerned text is measured, broken into lines and drawn with the kerning, so lines may wrap differently with it. It is **off by default**, so existing output does not change.

Switch it on for the whole document with the builder:

```java
builder.useFontKerning(true);
```

or per element with the CSS `font-kerning` property (inherited):

```css
body  { font-kerning: normal; } /* kerned, whatever the builder says */
.code { font-kerning: none; }   /* never kerned */
```

`font-kerning: auto` (the initial value) follows `useFontKerning`. Note that browsers kern `auto` text by default, so to match a browser either call `useFontKerning(true)` or set `font-kerning: normal`.

+ The kerning pairs come from the font's OpenType `GPOS` table (pair adjustment lookups of the `kern` feature) or, if it has none, from its TrueType `kern` table.
+ Only fonts with TrueType outlines (usually `.ttf`) added with `useFont` or `@font-face` are kerned. The built-in PDF fonts and OpenType fonts with CFF outlines are not.
+ Only left-to-right text is kerned; right-to-left text and list markers are not. No pair next to a soft hyphen is kerned.
+ The shrink-to-fit width (floats, inline blocks, table cells sized to their content) ignores kerning between words, so it can differ very slightly from the drawn text.

## Font performance tips
+ Prefer to programatically add fonts with the builder methods that take a ```File```. Providing a ```File``` directly means that the entire file may not have to be read to parse the font.
+ Always use a font metrics cache if performing multiple runs with the same fonts.
+ Specify font families in the ```font-family``` style property from most used to least used. This will mean that lesser used fonts do not always have to be loaded (provided a font metrics cache is present). Take this example - ```font-family: 'english', 'chinese', 'korean';```. The Chinese font will only be loaded if there are characters in the document not present in the English font and the Korean font will not be loaded unless the characters aren't present in English or Chinese.

### Built-in fonts and the PDFBox font cache

The first time a PDF built-in font (Times, Helvetica, Courier, Symbol, ZapfDingbats) is drawn with in a JVM, PDFBox scans all system fonts and writes its font cache (`.pdfbox.cache` in the user's home directory). That takes from a few hundred milliseconds to seconds, once per JVM, or every start when the cache can't be kept (containers).

+ From version `1.1.126` a built-in font is only loaded when text is actually drawn with it: when the CSS asks for it (`serif`, `sans-serif`, `monospace`, `Helvetica`, ...) or for a character none of the other fonts has. A document that only uses fonts added through the builder or `@font-face` no longer triggers the scan. Before, every document did ([#40](https://github.com/openhtmltopdf/openhtmltopdf/issues/40)).
+ `builder.useStandard14Fonts(false)` (from `1.1.126`) leaves the built-in fonts out entirely, as PDF/A conformance does. A character none of your fonts has is then drawn as `#`, and text whose `font-family` names none of your fonts is left out, so give `body` one of your fonts. Checkbox, radio and other form controls still use Helvetica and ZapfDingbats.
+ To pay for the scan at startup instead of on the first document: `org.apache.pdfbox.pdmodel.font.FontMappers.instance().getFontBoxFont("", null);`
+ To keep the cache somewhere that survives, for example baked into a container image: `-Dpdfbox.fontcache=/path/to/dir`.

## Java2D font handling
+ Currently, Java2D only supports ttf files. They can be specified programatically or via `@font-face` blocks. If you want to use fonts from the environment: `builder.useEnvironmentFonts(true)`. Be careful with environment fonts, you may get different results depending on what fonts are available.

## AutoFont
[AutoFont is a code sample](https://github.com/danfickle/openhtmltopdf/wiki/AutoFont) that helps to pull in all the fonts in a directory rather than having to explicitly list them. 

## Open issues
+ <s>Text justification support needs manual merge from [143](https://github.com/danfickle/openhtmltopdf/pull/143)</s> Implemented in RC15.
+ We need to unify the font loading and embedding as far as possible across PDF, SVG and MathML.
+ <s>Add programmatic methods to add fonts for Java2D renderer.</s> Implemented in 1.0.3.
+ Support OpenType when/if PDF-BOX/FONT-BOX do.

