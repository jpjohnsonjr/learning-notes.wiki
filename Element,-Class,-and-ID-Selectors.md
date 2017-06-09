# About
CSS selectors are used to tell which HTML element or set of elements to apply the CSS declarations to. Browser uses its selector API to traverse the DOM (Document Object Model) and pick out the elements matching the selector. Also useful for JavaScript. 

## Element Selectors
Specifies element name. For example:

    p {
      color: blue;
    }

"Color all text inside of `<p>` elements blue."

## Class Selectors
Creates a class that can be used to insert into an element. For example:

    .blue {
      color: blue;
    }

"Color everything to which this class has been added blue." For example:

    <p class="blue"> ... </p>
    <div class="blue"> ... </div>

