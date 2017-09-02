## Review

In coding the collapsible menu for David Chu's China Bistro, the menu in the mobile version did not automatically collapse when the body of the base was clicked on. The solution is a Javascript event handler; the second the element loses focus ("onBlur"), the menu collapses.

## Example

Take the following code:

    $(function () { // Same as document.addEventListener("DOMContentLoaded" ... // [1]

      // Same as document.querySelector("navbarToggle").addEventListener("blur")
      $("#navbarToggle").blur(function (event) { // [2]
        var screenWidth = window.innerWidth; // [3]
        if (screenWidth < 768 { 
          $("collapsable-nav").collapse('hide'); // [4]
        }
      });
    });

What's happening?

1. The `$` is the jQuery function. The `$` is the same thing as `document.addEventListener("DOMContentLoaded" ...). Means that this function will be executed when HTML has been processed, but before images and other extra resources have loaded.  
2. The `$` also serves as a query selector. In the above example, `$(#navbarToggle").blur(function (event) {` is the same as `document.querySelector("#navbarToggle").addEventListener("blur")`. The HTML file will have a button with id `navbarToggle`.
3. The value `window.innerWidth` means we're referring to the width of the browser, not the width of the whole monitor.
4. If below the desired screen width, use `collapse.js`.


