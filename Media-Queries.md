## About
Media queries allow grouping of styles together and targeting them to devices based on some criteria. Can provide different styles based on different screen sizes.

## Syntax

Looks like this:

    @media (max-width: 767px) {
      p {
        color: blue;
      }
    }

The `(max-width)` parameter is the media feature; resolves to TRUE or FALSE. If TRUE, styles within curly braces apply. Other feature parameters:

* `max-width`
* `min-width`
* `orientation`
* `screen`
* `print`

The most common are `max-width` and `min-width`. Can also be combined using logical operators, such as `and`, e.g.:

    @media (min-width: 768px) and (max-width: 991px) {...}

Also common is `or` which is indicated by a comma, e.g.:

    @media (max-width: 767px) , (min-width: 992px) {...}

Common approach: Start with base styles that apply across the board, then apply based on screen size. Be careful not to overlap range boundaries. For example:

    @media (min-width: 1200px) {...}
    @media (min-width: 992px) and (max-width: 1199px) {...}

Creating the max as 1200 in the second query would cause conflict; both styles would always apply. 

### Typical conventions

* "Large Devices" typically anything at least 1200px wide.
* To measure screen size on mac, use `command` `option` `i`, which will call up Chrome developer tool. Pixel size can be found in the upper right corner; measures dynamically as screen is re-sized. 
* Medium sized pixels are about 992px - 1199px. (These ranges come from the Twitter bootstrap.)
* Chrome developer tools include a cell-phone mode, device size.


