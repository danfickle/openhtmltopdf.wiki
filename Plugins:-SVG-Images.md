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
+ For info on using fonts with SVG, see [fonts page](Fonts).
+ From RC15, if you have the SVG plugin loaded and an external image ends with ```.svg``` it will be rendered as SVG.
+ URIs (for content such as raster images) in the SVG will NOT be resolved through any font resolver configured on the builder.

## SVG sizing
+ TODO
