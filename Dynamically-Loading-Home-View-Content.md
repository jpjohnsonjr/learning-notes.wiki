## About

On the restaurant web site, all of the main page content will load as a single page application, or SPA. This allows the least amount of the page to be updated to make it functional. Advantages are that this is faster and won't refresh the page for the user. Better user experience.

## How will it work?

In the HTML page, the main content will be removed from the HTML document and instead placed inside a `<div>` -- specifically:

    <div id="main-content" class="container"></div>

Content has been placed in a folder called `snippets` with file `home-snippet.html`. Trick is then to insert the main content into that container. 

The `script.js` file contains an immediately invoked function expression with syntax `(function (global) { ... } { ).

The `script.js` sets namespace as `var dc = {};`.

The `script.js` sets the homepage as follows: 

    var homeHTML = "snippets/home-snippet.html"

The `script.js` includes this "convenience" function for inserting innerHTML for "select":

    var insertHtml = function (selector, html) {
      var targetElem = document.querySelector(selector);
      targetElem.innerHTML = html;
    };

Includes also this function to display some kind of icon / animation so that the user knows that something is loading:

    var showLoading = function (selector) { 
      var html = "<div class='text-center'>";
      html += "<img src ='images/ajax-loader.gif'></div>";
      insertHtml(selector, html);
    };

(The `.gif` icon referenced here can be created at `www.ajaxload.info`.)

When page first loads, this code executes:

    showLoading(#main-content");
    $ajaxUtils.sendGetRequest( 
      homeHtml,
      function (responseText) { 
        document.querySelector(#main-content")
          .innerHTML = responseText;
      },
      false);
    });

Because passing false as last argument, processes synchronously. Sets inner HTML as whatever the response came back to be. 

