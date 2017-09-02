## About Ajax

Used to stand for "Asynchronous Javascript and XML". However, few apps use XML these days. Most now use plain text, plain HTML or JSON.

### Traditional Web App Flow

Web page --> Button is pressed, HTTP request sent --> Server

Server responds --> new page --> Web page

This happened even if returned page was 99% identical to original. Same page needed to be sent just to return a minor update. 

### Ajax Web App Flow

Web page --> HTTP Request sent by Javascript --> server

Server responds --> Small piece of data that's inserted into current page --> web page

Response is faster, uses less bandwidth, nicer user experience. 

### Synchronous vs. Asynchronous Exection

**Synchronous:** Execution of one instruction at a time. Can't start execution of another instruction until first is finished. 

**Asynchronous:** Execution of more than one instruction at a time.

Returns right away. Actual execution is done in a separate thread or process. 

### Browser components

Javascript engine (synchronous) may communicate with:

* Event queue
* HTML rendering
* webGL
* HTTP requestor --> asynchronous

In Ajax request process, the javascript engine continues to execute code even while waiting for a response from an HTTP requestor.

## Real example

Typical practice is to have a file called `ajax-utils.js`, sits above `script.js` file in HTML. Loaded in browser before script.js. File is wrapped in an IIFE -- Immediately Invoked Function Expression, i.e. 

    (function (global) { .. })(window); 

Next thing is set up a namespace for the utility:

    var ajaxUtils = {};

Function that returns an HTTP request object

    function getRequestObject() { 
      if (window.XMLHttpRequest) { // [1]
        return (new XMLHttpRequest()); [3]
      } 
      else if (window.ActiveXObject) { 
        // For very old IE browsers (optional)
        return (new ActiveXObject("Microsoft.XMLHTTP"));
      }
      else {
        global.alert("Ajax is not supported!"); [2]
        return(null);
      }
    }

What does the above code do? (Annotations cross referenced against above.)

1. Checks what type of object is available to us.
2. Just in case a browser does not support this -- probably won't happen
3. Writes new HTTP request object

Main function:

    ajaxUtils.sendGetRequest = 
      function(requestUrl, responseHandler) { [1]
        var request = getRequestObject(); [2]
        request.onreadystatechange = 
          function() { [3]
            handleResponse(request, responseHandler);
          };
        request.open("GET", requestUrl, true); [4]
        request.send(null); // for POST only [5]
      };

What is this function doing?

1. Parameters expected: The URL and the response handler that will deal with the response 
2. Gets the request object
3. When server is ready, this is the function that gets called
4. Opens the request, `true` sets it to an asynchronous request. Setting to false would cause server to wait for a response. We want it to be asynchronous.
5. Sends the request

When response is "ready", this is the function that gets called:

    function handleResponse(request, responseHandler) { 
      if ((request.readyState == 4) && 
         ((request.status == 200) { 
        responseHandler(request);
      } 
    }

Important to note is that the `request.readyState` must be `4` and the `request.status` must be `200`.

### Expose utility to the global object

Like so:

    global$ajaxUtils = ajaxUtils;

## How `ajaxUtils` interacts with the main `script.js` file

The `script.js` file contains the following:

    document.addEventListener("DOMContentLoaded", 
      function (event) { ... }

Meaning that the function only executes when the Document Object is loaded but hasn't yet loaded css.

### Unobtrusive event binding

The `script.js` file then also contains the following:

    document.querySelector("button") 
      .addEventListener("click", function () { 
        var self = this;
        var name = "";

Meaning to "listen" for when the button is clicked; creates variable `self` which is the document query selector (?) and creates a variable called `name` with no value added to it yet.

Then calls server to get the name:

    $ajaxUtils
      .sendGetRequest("/data/name.txt",
        function (request) { 
          self.name = request.responseText;
        });

    document.querySelector("#content")
        .innerHTML = "<h2>Hello " + 
          self.name + "!";
    });

This function gives the event binder the URL `/data/name.txt/` and a handler function. However, unless we put this query selector inside the `function (request)`, no value will be returned because it's an asynchronous call, so keeps processing even before finished. 



