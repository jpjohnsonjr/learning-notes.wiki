## About

We want the navigation tiles to differ in layout depending on screen size. In a 12-column grid layout, that means:

* Using class `col-md-4` to get three tiles across
* Using class `col-sm-6` to get two across
* Using class `col-xs-12` to stack tiles, one across

## Positioning children as absolute within a relative-positioned parent

Setting up the menu-categories tile to achieve this:

    <a href="menu-categories.html"><div id="menu-tile">

## Positioning background images as tiles

In CSS, start with something like this for the container:

    #menu-tile {
      background: url('../images/menu-tile.jpg') no-repeat;
      background-position: center;
    }

This will then refer to children of the container, for example the tile labels:

    #menu-tile span, #specials-tile span, #map-tile span {
      position: absolute;
      bottom: 0;
      right: 0;
      width: 100%;
      text-align: center;
      font-size: 1.6em;
      text-transform: uppercase;
      background-color: #000;
      color: #fff;
      opacity: .8;
    }

Meaning:
* The span element will be positioned absolutely within the menu tile.
* The span will be positioned at the bottom of the container and to the right of it.
* The span will stretch across 100% of its container element.
* The text will be white on black and the span element will be somewhat transparent (`opacity: .8;`)

## Embedding a Google map

Go to `maps.google.com`. Search for location. To get embedded map, go to "share or embed map" which will produce a link for an embedded map. Copy URL and insert into the HTML. Then use Embed Map to get an `<iframe>`. 

