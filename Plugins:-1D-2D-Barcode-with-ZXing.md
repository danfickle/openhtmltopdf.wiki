The [ZXing](https://github.com/zxing/zxing) plugin provide an easy way to embed 1D/2D barcode into your document.

## Example

You will need to define a size (width/height) for your object:


```html
<html>
  <body>
    <h1>Default barcode: qrcode</h1>
    <object type="image/barcode" style="width:60px;height:60px;" value="hello world"></object>
    <h1>Select barcode type:</h1>
    <object type="image/barcode" style="width:50px;height:20px;" value="123" format="CODE_39"></object>
    <h1>Encode hint</h1>
    <object type="image/barcode" style="width:100px;height:40px;border:1px solid red;" format="DATA_MATRIX" value="hello world">
      <encode-hint name="DATA_MATRIX_SHAPE" value="FORCE_RECTANGLE"></encode-hint>
    </object>
  </body>
</html>
```

````xml
  	<dependency>
  		<!-- Objects support plugin. -->
  		<groupId>com.openhtmltopdf</groupId>
  		<artifactId>openhtmltopdf-objects</artifactId>
  		<version>${openhtml.version}</version>
  	</dependency>
	<dependency>
  		<groupId>com.google.zxing</groupId>
  		<artifactId>javase</artifactId>
  		<version>3.4.0</version>
	</dependency>
````


````java
public static void main(String... args) throws Exception { 
        try (OutputStream os = new FileOutputStream("barcode.pdf")) {
            PdfRendererBuilder builder = new PdfRendererBuilder();
            builder.withUri("barcode.html");
            builder.useFastMode();
            builder.toStream(os);
            
            DefaultObjectDrawerFactory factory = new DefaultObjectDrawerFactory();
            factory.registerDrawer("image/barcode", new ZXingObjectDrawer());
            builder.useObjectDrawerFactory(factory);

            builder.run();
        }
}
````

## Result

![barcode-result](https://user-images.githubusercontent.com/498146/90395720-432d1b80-e095-11ea-927a-29278871a6bf.png)

## Parameters

### Format:

The `format` attribute is used for selecting the barcode format. You can choose the values from the [BarcodeFormat enum]( https://zxing.github.io/zxing/apidocs/com/google/zxing/BarcodeFormat.html)

### On and off color

You can define the "on" and "off" color of your barcode by using the `on-color` and `off-color` attributes. As defined in the [MatrixToImageConfig](https://zxing.github.io/zxing/apidocs/com/google/zxing/client/j2se/MatrixToImageConfig.html#MatrixToImageConfig-int-int-) constructor, it's specified as an ARGB value as an int. 

For example: `on-color="0xFF0000FF" off-color="0xFFFFFFFF"`

### Encode hints

You can pass rendering hint by using a `<encode-hint name="NAME" value="VALUE"></encode-hint>` element.

The accepted name/value are defined in the [EncodeHintType enum](https://zxing.github.io/zxing/apidocs/com/google/zxing/EncodeHintType.html).