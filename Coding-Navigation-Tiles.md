## About

We want the navigation tiles to differ in layout depending on screen size. In a 12-column grid layout, that means:

* Using class `col-md-4` to get three tiles across
* Using class `col-sm-6` to get two across
* Using class `col-xs-12` to stack tiles, one across

## Positioning children as absolute within a relative-positioned parent

Setting up the menu-categories tile to achieve this:

    <a href="menu-categories.html"><div id="menu-tile">