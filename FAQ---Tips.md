### Image link
If you require a plain image link, you can make the surrounding `a` tag `inline-block` and turn off text decorations. Also remove any whitespace between the `a` tag and `img` tag.
````html
<a href="https://github.com" style="display:inline-block; text-decoration: none;"><img src="some-image.jpg" alt="Something" /></a>
````
Tip derived from [#495](https://github.com/danfickle/openhtmltopdf/issues/495)

### Modifying unsupported HTML at runtime
If your tool generates unsupported markup, you may be able to change it at runtime to something supported by this library. To do this register a DOM mutator. Here is one that converts font tag color attributes (`<font color="#ff00ff">`) to CSS:
````java
        FSDOMMutator domChanger = (doc) -> {
            // doc is a mutable org.w3c.dom.Document.
            NodeList fontTags = doc.getElementsByTagName("font");

            for (int i = 0; i < fontTags.getLength(); i++) {
                Element fontTag = (Element) fontTags.item(i);

                if (fontTag.hasAttribute("color")) {
                    String color = fontTag.getAttribute("color");

                    if (!fontTag.hasAttribute("style")) {
                        fontTag.setAttribute("style", "color: " + color + ';');
                    } else {
                        String oldStyle = fontTag.getAttribute("style");
                        String newStyle = oldStyle + "; color: " + color + ';';

                        fontTag.setAttribute("style", newStyle);
                    }
                }
            }
        };
````
You register dom mutators with the builder:
````java
builder.addDOMMutator(domChanger);
````
Tip related to [#736](https://github.com/danfickle/openhtmltopdf/issues/736)