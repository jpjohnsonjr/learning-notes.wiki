## About
Relative and Absolute Element Positioning are "alternative" because they are alternative to the normal document flow. Allow to specify precise offsets. In contrast to _static positioning_, which is the normal, default document flow.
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

This means the offset is 50px _from_ the left and 50px _from_ the top, so it's below and two the right of its default position. 