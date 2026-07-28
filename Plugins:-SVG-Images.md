## Simple example
````html
<html>
<body>

<svg xmlns="http://www.w3.org/2000/svg" height="100" width="100">
  <circle cx="50" cy="50" r="40" stroke="black" stroke-width="3" fill="red" />
</svg> 
 
</body>
</html>
````
````java
public static void main(String... args) throws Exception { 
        try (OutputStream os = new FileOutputStream("/Users/me/Documents/pdf-issues/output/circle.pdf")) {
            PdfRendererBuilder builder = new PdfRendererBuilder();
            builder.withUri("file:///Users/me/Documents/pdf-issues/circle.html");
            builder.useFastMode();
            builder.toStream(os);
            builder.useSVGDrawer(new BatikSVGDrawer()); // Load SVG support plugin
            builder.run();
        }
}
````
````xml
  	<dependency>
  		<!-- SVG support plugin. -->
  		<groupId>com.openhtmltopdf</groupId>
  		<artifactId>openhtmltopdf-svg-support</artifactId>
  		<version>${openhtml.version}</version>
  	</dependency>
````

## Notes
+ The ```svg``` element must include the namespace attribute: ```xmlns="http://www.w3.org/2000/svg"```
+ SVG content, like other XML, should only come from a trusted source.
+ From RC21, the default constructor for `BatikSVGDrawer` hooks into Batik to disallow scripts and external resource requests. If you'd like the old behavior that allowed external resource requests (including `file://`) and possibly scripts please use the new constructor: `builder.useSVGDrawer(new BatikSVGDrawer(SvgScriptMode.INSECURE_ALLOW_SCRIPTS, SvgExternalResourceMode.INSECURE_ALLOW_EXTERNAL_RESOURCE_REQUESTS));`.
+ For info on using fonts with SVG, see [fonts page](Fonts).
+ From RC15, if you have the SVG plugin loaded and an external image ends with ```.svg``` it will be rendered as SVG.

## SVG as a CSS image

From version `1.1.64` an SVG can be used wherever CSS takes an image, not only in a
```svg``` or ```img``` element. It stays vector art rather than being rasterized:

````css
div.logo {
  background-image: url(images/logo.svg);
}
ul.ticks {
  list-style-image: url(images/tick.svg);
}
div.inline {
  /* A percent encoded data URI. */
  background-image: url("data:image/svg+xml,%3Csvg%20xmlns='http://www.w3.org/2000/svg'%20width='20'%20height='20'%3E%3Ccircle%20cx='10'%20cy='10'%20r='8'%20fill='none'%20stroke='%23cc0000'%20stroke-width='2'/%3E%3C/svg%3E");
}
````

+ Works for ```background-image```, ```list-style-image``` and ```img```, with both
  output devices (PDF and Java2D).
+ **The SVG plugin must be registered**, via ```builder.useSVGDrawer(new BatikSVGDrawer())```.
  Without it the SVG is skipped and the reason is logged once, rather than being reported
  as an unrecognized image format for every box it would have been painted in.
+ An SVG is recognized by a ```.svg``` extension (a query string or fragment is ignored,
  so ```logo.svg?v=2``` works), by an ```image/svg+xml``` data URI, or — for a resource
  whose URI gives nothing away, such as one served by a script — by sniffing the start of
  the content for an ```svg``` element.
+ **Data URIs** are supported in both flavours: base 64 encoded, and plain
  percent encoded (```data:image/svg+xml,<svg ...>```), which is the form usually used for
  small inline images in CSS. Before `1.1.64` the plain flavour was never percent decoded,
  so it did not work even in an ```img``` element. Decoding is lenient, so the unencoded
  percent signs that inline SVGs are full of survive.
+ Remember that the document is parsed as XML, so a data URI written into a ```style```
  element (rather than an external stylesheet) must not contain a raw ```<```. Percent
  encode it as ```%3C```, escape it as ```&lt;```, or use the base 64 form.
+ A repeating background is drawn once and stamped for each tile, so a tiled SVG
  background does not grow the PDF per tile.
+ Third party ```SVGDrawer``` implementations that do not implement the new
  ```buildStandaloneSVGImage``` method keep working for replaced elements; a CSS image is
  skipped with a log message.

### Sizing an SVG used as a CSS image

Icons are commonly written with no size of their own — percentages, or a ```viewBox```
and nothing else. Such an SVG is given the size CSS says it should have, as a browser
would:

+ it is first given the *default object size* — the area it is painted into, i.e. the
  background positioning area — with the ```viewBox``` ratio preserved, so the image is
  drawn as large as it fits without changing shape (i.e. ```contain```). With no
  ```viewBox``` it simply fills the area.
+ ```background-size``` is then applied on top and wins, exactly as for a raster image.

The viewport is set to the resulting size, so percentages *inside* the SVG resolve
against it. An SVG that carries an absolute ```width``` and ```height``` is used at that
size, as before.

A ```width``` or ```height``` **attribute on the SVG root** must be an absolute length
here: there is no element behind a CSS image for a relative unit such as ```2em``` to be
resolved against, so it is ignored with a warning and the default size is used. Give the
SVG a ```viewBox``` or an absolute width and height to avoid this. A percentage is fine —
it simply means the SVG has no size of its own, which is the case handled above.

## SVG sizing (replaced elements)
+ The size of the SVG box is determined by CSS and attributes in the following order, from highest priority to lowest:
  + `min-width`/`min-height` CSS properties
  + ```max-width```/```max-height``` CSS properties
  + ```width```/```height``` CSS properties
  + ```width```/```height``` attributes (unit-less integers declaring the size in pixels)
  + ```viewBox``` attribute (four unit-less integers, the last two of which are treated as declaring the size in pixels)
  + default dimensions (400px x 400px)
+ The actual SVG image will ONLY be scaled to fit the box if the size is provided by CSS properties AND either the ```width``` and ```height``` attributes are valid or a valid ```viewBox``` attribute is provided.
+ The aspect ratio of the image will always be preserved.

## SVG Sprites

Openhtmltopdf supports sprites. You can use it like this (note this example requires external resource requests to be enabled): 

```
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width="20" height="20">
   <use xlink:href="img/sprites/brands.svg#my-awesome-brand"></use>
</svg>
```

Pay attention if using relative (`img/sprite.svg`) or absolute (`/img/sprite.svg`) paths. 
You can also use a remote file for a sprite: `<use xlink:href="http://localhost:8080/img/sprites/solid.svg#my-sprite" ></use>`

## Open issues
+ <s>```min-height```/```min-width``` are not implemented</s>. Implemented in version `1.0.0`.
+ Chrome seems to use ```display: inline-block``` while we use a default of ```block```.
+ Chrome seems to only scale if a ```viewBox``` attribute is present while we also scale if ```width```/```height``` attributes are provided.
+ ```page-break-inside: avoid``` is ignored on ```svg``` elements and they can be rendered over two or more pages.
+ <s>URIs (for content such as raster images) in the SVG will NOT be resolved through any URI resolver configured on the builder see https://github.com/danfickle/openhtmltopdf/issues/444.</s> Implemented in 1.0.3.
+ Multiple identical SVGs are not cached, even if included using the `img` tag.