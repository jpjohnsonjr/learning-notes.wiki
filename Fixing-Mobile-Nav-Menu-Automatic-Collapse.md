## Review

In coding the collapsible menu for David Chu's China Bistro, the menu in the mobile version did not automatically collapse when the body of the base was clicked on. The solution is a Javascript event handler; the second the element loses focus ("onBlur"), the menu collapses.

## Example

Take the following code:

    $(function () { // Same as document.addEventListener("DOMContentLoaded" ... [1]

      // Same as document.querySelector("navbarToggle").addEventListener("bl
      $("#navbarToggle").blur(function (event) { 
        var screenWidth = window.innerWidth;
        if (screenWidth < 768 { 
          $("collapsable-nav").collapse('hide');
        }
      });
    });

What's happening?

1. The `$` is the jQuery function. The `$` is the same thing as `document.addEventListener("DOMContentLoaded" ...)


