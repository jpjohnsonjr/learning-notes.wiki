## About
Relative and Absolute Element Positioning are "alternative" because they are alternative to the normal document flow. Allow to specify precise offsets. In contrast to _static positioning_, which is the normal, default document flow. By default, all elements except the `<html>` element default to static positioning. The `<html>` element defaults to relative.

### Relative positioning
Element is positioned relative to its position in the normal document flow. Offsets positioning relative to the normal position. Properties are:
* Top
* Bottom
* Left
* Right

The element is NOT taken out of normal document flow. Original spot is preserved, even though it is visually offset. Meaning of attributes can be a bit confusing. For example:

    p {
      position: relative;
      top: 50px;
      left: 50px;
    }

This means the offset is 50px _from_ the left and 50px _from_ the top, so it's below and two the right of its default position. Can also use negative values.

### Absolute Positioning

All offsets are relative to the position of the nearest ancestor which has positioning set on it, other than static. Setting position of absolute takes element out of normal document flow. If container element is offset, everything else in container element is offset. 

