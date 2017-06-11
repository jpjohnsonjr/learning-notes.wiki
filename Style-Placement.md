# Why It Matters
Style placement can affect how reusable styles are as well as which styles override other styles.

## Possible Placements

* Inside `<style>` tags in the `<head>` section. Better than inline style, but not good if you have a lot of pages. 
* Can also be applied directly in the element as a `style` attribute, i.e., `<p style="text-align: center;">` -- Least reusable way to apply CSS styles. Least preferred; to be avoided.
* External to the page and linked back in: External style sheets. _External Stylesheets_

**External Stylesheets**

Method:

    <html>
    <head>
    <meta charset="utf-8">
    <title>Style Placement</title>
    <link rel="stylesheet" href="style.css">

These carry filename like `style.css`. This is a best practice. 



