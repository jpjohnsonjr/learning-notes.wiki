## What They Do

Pseudo-class selectors target the ability to 
* style things that can't(?) be targeted by simple combinations of regular selectors
* style based on user interaction with the page -- for example, if the user hovers over an element

## How They're Specified

    selector:pseudo-class {
      ...
    }

There are many pseudo-class selectors. Course covers at this point:

* `:link` - Used to style how a link looks _before_ it has been visited
* `:visited` - Used to style how a link looks _after_ it has been visited
* `:hover` - Used to style link that is being moused over
* `:active` - Used to style link that is active
* `:nth-child(...)`- Used to target a specific child element of an element

### Usage

**Example of `:link` and `:visited`**

    a:link, a:visited {       /* style <a> tags this way whether visited or unvisted
      _text-decoration_: none;    /* no underline (nor bold nor ital)
      _background-color_: green;    /* give it a green background color
      _border_: 1px solid blue;    /* give it a solid blue background color, 1 px wide
      _color_: black;    /* make the text color black
      _display_: block;    /* style it like a block element rather than an inline element
      _width_: 200px;    /* make the block 200 px wide
      _text-align_: center;    /* center the text
      _margin-bottom_: 1px;    /* make the bottom margin 1 px tall
    }

**Example of `:hover` and `:active`**

    a:hover, a:active {
      _background-color_: red;
      _color_: purple
    }

**Syntax of `:nth-child`**

    header li:nth-child(3) {
      _font-size_: 24px;
    }

If this application seems unclear, can be used also as follows:

    section div:nth-child(odd) { ...

The above code will apply the styling to the odd-numbered children in the list. Useful for zebra striping tables, for example. 