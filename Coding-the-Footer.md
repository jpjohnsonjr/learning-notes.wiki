## About

New in this section:
* Uses `<footer>` semantic element with Bootstrap `class="panel-footer"`.
* Uses `<section>` semantic element.

## For smaller screen sizes

* Uses `<hr>` for horizontal rule and assigns a `visible-xs` class to it so that it only appears when the screen size is extra small.
* Styles the `<hr>` tag so that when it is a child of a `<section>` it styles a bit different

This last difference looks like this in code:

    .panel-footer section hr {
      width: 50%;
    }

Meaning: In the panel footer, element `<section>`, child `<hr>`, make the width 50%.


