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


 

