### `-fs-border-rendering: no-bevel`
This property, which is set to `auto` by default, can be used to turn off bevels on borders for a box and its descendants (it inherits). Unfortunately, bevels on a box, such as a table cell can cause viewers to anti-alias border lines. This leads to ugly effects such as some borders, despite being the same width, looking thicker or thinner than others. See [#752](https://github.com/danfickle/openhtmltopdf/issues/752) for a screenshot. This property was implemented in [PR#761](https://github.com/danfickle/openhtmltopdf/pull/761) and **will** be released in version `1.0.10`. The property is only honored for `solid` borders with zero `border-radius`.
Example:
````css
table {
  border-collapse: collapse;
  -fs-border-rendering: no-bevel;
}
````


### `-fs-max-justification-inter-char` and `-fs-max-justification-inter-word`
These properties control the maximum extra space that the justification algorithm can use when `text-align: justify` is in effect. The initial value for inter character space is **0.5 millimetres** and inter word spacing is **2 centimetres**. These properties can only be used on block and block-like (such as table cells) elements. These properties **inherit** by default. 

Note: These properties are instead of the [text-justify](https://developer.mozilla.org/en-US/docs/Web/CSS/text-justify) property which only allows a on/off for inter-word/inter-char spacing rather than a configurable length.
