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

## Key Attributes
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

_Box-sizing is not inherited by default._ In order to get it to inherit, use the `*` selector; means select every element. This is called "CSS resetting".

---
### `overflow`
What to do if the content goes outside of the box:

* **Visible** - Allows it to be visible
* **Hidden** - Clips off where the box ends.
* **Auto** - Insert scroll bars wherever needed.

Scrolling areas inside of scrolling areas is not preferred.

## Cumulative margins

Margins that are left-to-right (neighboring) are cumulative. So, if element on the left has margin of 30px, element on the right 20px, will have a total margin between them of 50 px.

This is not the case for stacked elements. When one element is on top of the other, i.e., 20 px on the top and 30 px on the bottom, they will collapse. The larger margin will win, so the total will be 30 px. 



