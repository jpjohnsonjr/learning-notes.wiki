## About
In HTML, each document is considered a "box". The box has:

* Padding
* Border
* Margin

The "box" model refers to:

* The components that make up the box
* The rules that govern how these box components affect the layout
* How width and height of the box are calculated

For reference, see in course files `box-model-before.html`.

The `user agent stylesheet` is the default browser stylesheet. If you don't specify a style, it defaults to this style. 

## Attributes
---
### `padding`
Usage:
`padding: 10px 10px 10px 10px` -- measurements refer to, in this order, top, right, bottom, left. If they are to be the same all around, can also just use the first parameter. 

---
### `border`
Usage
`border: 8px solid black;` -- Parameters are `[thickness]``[texture]``[color]`.

---
### `border-box`
This is a sizing model that was introduced in CSS3 to make it easier to calculate the width of box content. It assigns the total width of a content box to include `border` and `padding`, measured in pixels.